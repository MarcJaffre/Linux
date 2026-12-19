# Architecture Multi-WAN L2TP en Cascade (MikroTik ↔ OPNsense)

## 1. Schéma d'Architecture (Mermaid)

```mermaid
flowchart TD
    PHY["Routeur Physique / FAI<br/>Passerelle : 192.168.0.1/24"] --> WAN1["WAN 1 : 192.168.0.5<br/>(IP Publique MikroTik)"]
    PHY --> WAN2["WAN 2 : 192.168.0.6<br/>(IP Publique Principale OPNsense)"]
    PHY --> WAN3["WAN 3 : 192.168.0.7<br/>(IP Publique Service / VLAN)"]

    subgraph MIKROTIK ["MIKROTIK (Serveur L2TP & NAT 1:1)"]
        WAN1
        WAN2 -- "dstnat <-> srcnat (1:1)" --> LAN_TRANSIT["Port Interco OPNsense (ether2)<br/>192.168.50.1/30"]
        WAN3 -- "dstnat -> 192.168.100.2" --> L2TP1_MT["Tunnel L2TP #1 (192.168.100.0/30)<br/>Local: 192.168.100.1"]
    end

    LAN_TRANSIT --- OPN_TRANSIT["OPNsense Interface WAN (Principale)<br/>192.168.50.2/30 (Sortie = 192.168.0.6)"]
    L2TP1_MT <==>|"Session L2TP #1 (User: opn-wan3)"| L2TP1_OPN["OPNsense Interface WAN_PUB2<br/>IP: 192.168.100.2/30 (Sortie = 192.168.0.7)"]

    subgraph OPNSENSE ["OPNSENSE (Pare-feu & Routage Multi-WAN)"]
        OPN_TRANSIT -- "NAT / Trafic Système" --> VLAN10["VLAN 10 (192.168.10.0/24)<br/>Machines / Services Groupe 1"]
        L2TP1_OPN -- "NAT / Port Forward" --> VLAN20["VLAN 20 (192.168.20.0/24)<br/>Machines / Services Groupe 2"]
    end
```

---

## 2. Plan d'Adressage IP (Classe C & Tunnels `/30`)

| Équipement / Lien     | Interface / Session | Adresse IP / Masque          | Rôle                                                |
| :-------------------- | :------------------ | :--------------------------- | :-------------------------------------------------- |
| **Routeur Physique**  | LAN                 | `192.168.0.1/24`             | Passerelle amont (Internet / Labo)                  |
| **MikroTik (WAN 1)**  | `ether1`            | `192.168.0.5/24`             | IP publique propre au MikroTik & serveur L2TP       |
| **MikroTik (WAN 2)**  | `ether1`            | `192.168.0.6/24`             | IP publique principale attribuée à OPNsense (NAT 1:1)|
| **MikroTik (WAN 3)**  | `ether1`            | `192.168.0.7/24`             | IP publique secondaire transportée via L2TP #1      |
| **Lien Interco**      | `ether2` ↔ `WAN`    | `192.168.50.0/30` (`.1`/`.2`)| Lien direct MikroTik ↔ OPNsense (porte `192.168.0.6`)|
| **Session L2TP #1**   | `opn-wan3`          | `192.168.100.0/30` (`.1`/`.2`)| Tunnel L2TP dédié à l'IP `192.168.0.7`              |

---

## 3. Configuration MikroTik (`192.168.0.5`)

### A. Déclaration des IP WAN et Interconnexion (`IP > Addresses`)

| Address           | Network        | Interface | Commentaire                           |
| :---------------- | :------------- | :-------- | :------------------------------------ |
| `192.168.0.5/24`  | `192.168.0.0`  | `ether1`  | IP Publique 1 (MikroTik)              |
| `192.168.0.6/24`  | `192.168.0.0`  | `ether1`  | IP Publique 2 (OPNsense Principal)    |
| `192.168.0.7/24`  | `192.168.0.0`  | `ether1`  | IP Publique 3 (Tunnel L2TP #1)        |
| `192.168.50.1/30` | `192.168.50.0` | `ether2`  | Lien physique direct vers OPNsense    |

### B. Profil et Utilisateur L2TP (`PPP > Profiles` & `PPP > Secrets`)

| Menu MikroTik      | Nom              | Local Address   | Remote Address  | Service | Password      |
| :----------------- | :--------------- | :-------------- | :-------------- | :------ | :------------ |
| **PPP > Profiles** | `prof-l2tp-wan3` | `192.168.100.1` | `192.168.100.2` | -       | -             |
| **PPP > Secrets**  | `opn-wan3`       | *(via profil)*  | *(via profil)*  | `l2tp`  | `SecretPass3` |

### C. Règles NAT 1:1 (`IP > Firewall > NAT`)

> ⚠️ **Important :** Ne pas rediriger `192.168.0.5` afin de conserver l'accès administration au MikroTik.

| Rôle                                  | Chain    | Dst. Address  | Src. Address    | Action    | To Addresses    |
| :------------------------------------ | :------- | :------------ | :-------------- | :-------- | :-------------- |
| Entrant WAN 2 → OPNsense Principal    | `dstnat` | `192.168.0.6` | -               | `dst-nat` | `192.168.50.2`  |
| Sortant OPNsense Principal → WAN 2    | `srcnat` | -             | `192.168.50.2`  | `src-nat` | `192.168.0.6`   |
| Entrant WAN 3 → Tunnel L2TP #1        | `dstnat` | `192.168.0.7` | -               | `dst-nat` | `192.168.100.2` |
| Sortant Tunnel L2TP #1 → WAN 3        | `srcnat` | -             | `192.168.100.2` | `src-nat` | `192.168.0.7`   |

### D. Pare-feu MikroTik (`IP > Firewall > Filter Rules`)

| Ordre | Rôle                         | Chain     | Src. Address   | Protocol   | Dst. Port | Connection NAT State | Action   |
| :---- | :--------------------------- | :-------- | :------------- | :--------- | :-------- | :------------------- | :------- |
| **1** | Autoriser L2TP depuis OPN    | `input`   | `192.168.50.2` | `17 (udp)` | `1701`    | -                    | `accept` |
| **2** | Autoriser trafic NAT entrant | `forward` | -              | -          | -         | `dstnat`             | `accept` |
| **3** | Autoriser trafic sortant OPN | `forward` | -              | -          | -         | `new,established`    | `accept` |

---

## 4. Configuration OPNsense (`192.168.50.2`)

### A. Interface WAN Principale (`Interfaces > [WAN]`) — *Consomme `192.168.0.6`*

| Paramètre              | Valeur                                      |
| :--------------------- | :------------------------------------------ |
| **IPv4 Configuration** | `Static IPv4`                               |
| **IPv4 Address**       | `192.168.50.2/30`                           |
| **IPv4 Upstream GW**   | `192.168.50.1` *(MikroTik Interco)*         |
| **Block private nets** | `Décoché`                                   |

### B. Lien Point-à-Point L2TP (`Interfaces > Point-to-Point > Devices`) — *Consomme `192.168.0.7`*

| Périphérique | Link Type | Link Interface | Username   | Password      | Gateway (MikroTik Interco) |
| :----------- | :-------- | :------------- | :--------- | :------------ | :------------------------- |
| `l2tp0`      | `L2TP`    | `WAN`          | `opn-wan3` | `SecretPass3` | `192.168.50.1`             |

### C. Assignation de l'interface Tunnel (`Interfaces > Assignments`)

| Device  | Nom d'interface | IPv4 Type | IP attribuée       | Passerelle créée | Block private networks |
| :------ | :-------------- | :-------- | :----------------- | :--------------- | :--------------------- |
| `l2tp0` | `WAN_PUB2`      | `L2TP`    | `192.168.100.2/30` | `WAN_PUB2_GW`    | `Décoché`              |

### D. NAT vers vos VLANs (`Firewall > NAT > Port Forward`)

| Interface d'arrivée | Protocol | Destination        | Dst. Port | Redirect Target IP | Redirect Port | VLAN de destination           |
| :------------------ | :------- | :----------------- | :-------- | :----------------- | :------------ | :---------------------------- |
| `WAN`               | `TCP`    | `WAN address`      | `443`     | `192.168.10.50`    | `443`         | **VLAN 10** (via `192.168.0.6`)|
| `WAN_PUB2`          | `TCP`    | `WAN_PUB2 address` | `443`     | `192.168.20.50`    | `443`         | **VLAN 20** (via `192.168.0.7`)|
