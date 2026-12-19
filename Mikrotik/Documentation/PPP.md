# Architecture Multi-WAN L2TP en Cascade (MikroTik ↔ OPNsense)

## 1. Schéma d'Architecture (Mermaid)

```mermaid
flowchart TD
    PHY["Routeur Physique / FAI<br/>Passerelle : 192.168.0.1/24"] --> WAN1["WAN 1 : 192.168.0.5<br/>(Admin & Serveur L2TP MikroTik)"]
    PHY --> WAN2["WAN 2 : 192.168.0.6<br/>(IP WAN Client 1)"]
    PHY --> WAN3["WAN 3 : 192.168.0.7<br/>(IP WAN Client 2)"]

    subgraph MIKROTIK ["MIKROTIK (Serveur L2TP & NAT 1:1)"]
        WAN1
        WAN2 -- "dstnat -> 192.168.100.2" --> L2TP1_MT["Tunnel L2TP #1 (192.168.100.0/30)<br/>Local: 192.168.100.1"]
        WAN3 -- "dstnat -> 192.168.101.2" --> L2TP2_MT["Tunnel L2TP #2 (192.168.101.0/30)<br/>Local: 192.168.101.1"]
        LAN_TRANSIT["Port Interco OPNsense<br/>192.168.50.1/30"]
    end

    LAN_TRANSIT --- OPN_TRANSIT["OPNsense Interface Transit (WAN)<br/>192.168.50.2/30 (GW: 192.168.50.1)"]

    L2TP1_MT <==>|"Session L2TP #1 (User: opn-wan2)"| L2TP1_OPN["Interface WAN_PUB1<br/>IP: 192.168.100.2/30"]
    L2TP2_MT <==>|"Session L2TP #2 (User: opn-wan3)"| L2TP2_OPN["Interface WAN_PUB2<br/>IP: 192.168.101.2/30"]

    subgraph OPNSENSE ["OPNSENSE (Client Multi-L2TP & Pare-feu)"]
        OPN_TRANSIT
        L2TP1_OPN -- "NAT / Port Forward" --> VLAN10["VLAN 10 (192.168.10.0/24)<br/>Machines / VMs Groupe 1"]
        L2TP2_OPN -- "NAT / Port Forward" --> VLAN20["VLAN 20 (192.168.20.0/24)<br/>Machines / VMs Groupe 2"]
    end
```

---

## 2. Plan d'Adressage IP (Classe C & Tunnels `/30`)

| Équipement / Lien     | Interface / Session | Adresse IP / Masque          | Rôle                                           |
| :-------------------- | :------------------ | :--------------------------- | :--------------------------------------------- |
| **Routeur Physique**  | LAN                 | `192.168.0.1/24`             | Passerelle amont (Internet / Labo)             |
| **MikroTik (WAN)**    | `ether1` (WAN 1)    | `192.168.0.5/24`             | IP principale MikroTik                         |
| **MikroTik (WAN)**    | `ether1` (WAN 2)    | `192.168.0.6/24`             | IP WAN dédiée au Tunnel L2TP #1                |
| **MikroTik (WAN)**    | `ether1` (WAN 3)    | `192.168.0.7/24`             | IP WAN dédiée au Tunnel L2TP #2                |
| **Lien Interco**      | `ether2` ↔ `WAN`    | `192.168.50.0/30` (`.1`/`.2`)| Lien physique direct MikroTik ↔ OPNsense       |
| **Session L2TP #1**   | `opn-wan2`          | `192.168.100.0/30` (`.1`/`.2`) | Transporte 100% du trafic de `192.168.0.6`     |
| **Session L2TP #2**   | `opn-wan3`          | `192.168.101.0/30` (`.1`/`.2`) | Transporte 100% du trafic de `192.168.0.7`     |

---

## 3. Configuration MikroTik (`192.168.0.5`)

### A. Déclaration des IP WAN et Interconnexion (`IP > Addresses`)

| Address           | Network        | Interface | Commentaire                        |
| :---------------- | :------------- | :-------- | :--------------------------------- |
| `192.168.0.5/24`  | `192.168.0.0`  | `ether1`  | WAN Principal MikroTik             |
| `192.168.0.6/24`  | `192.168.0.0`  | `ether1`  | WAN 2 -> Tunnel L2TP #1            |
| `192.168.0.7/24`  | `192.168.0.0`  | `ether1`  | WAN 3 -> Tunnel L2TP #2            |
| `192.168.50.1/30` | `192.168.50.0` | `ether2`  | Lien physique direct vers OPNsense |

### B. Profils et Utilisateurs L2TP (`PPP > Profiles` & `PPP > Secrets`)

| Menu MikroTik      | Nom              | Local Address   | Remote Address  | Service | Password      |
| :----------------- | :--------------- | :-------------- | :-------------- | :------ | :------------ |
| **PPP > Profiles** | `prof-l2tp-wan2` | `192.168.100.1` | `192.168.100.2` | -       | -             |
| **PPP > Profiles** | `prof-l2tp-wan3` | `192.168.101.1` | `192.168.101.2` | -       | -             |
| **PPP > Secrets**  | `opn-wan2`       | *(via profil)*  | *(via profil)*  | `l2tp`  | `SecretPass2` |
| **PPP > Secrets**  | `opn-wan3`       | *(via profil)*  | *(via profil)*  | `l2tp`  | `SecretPass3` |

### C. Redirection intégrale du trafic WAN vers chaque tunnel (`IP > Firewall > NAT`)

> ⚠️ **Important :** Ne pas rediriger `192.168.0.5` afin de conserver l'administration du MikroTik.

| Rôle                               | Chain    | Dst. Address  | Src. Address    | Action    | To Addresses  |
| :--------------------------------- | :------- | :------------ | :-------------- | :-------- | :------------ |
| Tout trafic WAN 2 → Tunnel L2TP #1 | `dstnat` | `192.168.0.6` | -               | `dst-nat` | `192.168.100.2` |
| Tout trafic WAN 3 → Tunnel L2TP #2 | `dstnat` | `192.168.0.7` | -               | `dst-nat` | `192.168.101.2` |
| Sortie NAT Tunnel #1 → WAN 2       | `srcnat` | -             | `192.168.100.2` | `src-nat` | `192.168.0.6` |
| Sortie NAT Tunnel #2 → WAN 3       | `srcnat` | -             | `192.168.101.2` | `src-nat` | `192.168.0.7` |

### D. Pare-feu MikroTik (`IP > Firewall > Filter Rules`)

| Ordre | Rôle                         | Chain     | Src. Address    | Protocol   | Dst. Port | Connection NAT State | Action   |
| :---- | :--------------------------- | :-------- | :-------------- | :--------- | :-------- | :------------------- | :------- |
| **1** | Autoriser L2TP depuis OPN    | `input`   | `192.168.50.2`  | `17 (udp)` | `1701`    | -                    | `accept` |
| **2** | Autoriser trafic NAT entrant | `forward` | -               | -          | -         | `dstnat`             | `accept` |
| **3** | Autoriser trafic sortant OPN | `forward` | -               | -          | -         | `new,established`    | `accept` |

---

## 4. Configuration OPNsense (`192.168.50.2`)

### A. Interface de Transit physique (`Interfaces > [WAN]`)

| Paramètre              | Valeur                                      |
| :--------------------- | :------------------------------------------ |
| **IPv4 Configuration** | `Static IPv4`                               |
| **IPv4 Address**       | `192.168.50.2/30`                           |
| **IPv4 Upstream GW**   | `192.168.50.1` *(MikroTik Interco)*         |
| **Block private nets** | `Décoché`                                   |

### B. Création des 2 liens Point-à-Point (`Interfaces > Point-to-Point > Devices`)

| Périphérique | Link Type | Link Interface | Username   | Password      | Gateway (MikroTik Interco) |
| :----------- | :-------- | :------------- | :--------- | :------------ | :------------------------- |
| `l2tp0`      | `L2TP`    | `WAN`          | `opn-wan2` | `SecretPass2` | `192.168.50.1`             |
| `l2tp1`      | `L2TP`    | `WAN`          | `opn-wan3` | `SecretPass3` | `192.168.50.1`             |

### C. Assignation des interfaces (`Interfaces > Assignments`)

| Device  | Nom d'interface | IPv4 Type | IP attribuée       | Passerelle créée | Block private networks |
| :------ | :-------------- | :-------- | :----------------- | :--------------- | :--------------------- |
| `l2tp0` | `WAN_PUB1`      | `L2TP`    | `192.168.100.2/30` | `WAN_PUB1_GW`    | `Décoché`              |
| `l2tp1` | `WAN_PUB2`      | `L2TP`    | `192.168.101.2/30` | `WAN_PUB2_GW`    | `Décoché`              |

### D. NAT vers vos VLANs (`Firewall > NAT > Port Forward`)

| Interface d'arrivée | Protocol | Destination        | Dst. Port | Redirect Target IP | Redirect Port | VLAN de destination |
| :------------------ | :------- | :----------------- | :-------- | :----------------- | :------------ | :------------------ |
| `WAN_PUB1`          | `TCP`    | `WAN_PUB1 address` | `443`     | `192.168.10.50`    | `443`         | **VLAN 10** (VM 1)  |
| `WAN_PUB2`          | `TCP`    | `WAN_PUB2 address` | `443`     | `192.168.20.50`    | `443`         | **VLAN 20** (VM 2)  |
