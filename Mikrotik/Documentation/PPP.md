# Architecture Multi-WAN L2TP : 1 Session L2TP par IP Publique (MikroTik ↔ OPNsense)

## 1. Schéma d'Architecture (Mermaid)

```mermaid
flowchart TD
    INET["Internet / FAI"] --> WAN1["WAN 1 : 203.0.113.1<br/>(Admin & Serveur L2TP MikroTik)"]
    INET --> WAN2["WAN 2 : 203.0.113.2<br/>(IP Publique Client 1)"]
    INET --> WAN3["WAN 3 : 203.0.113.3<br/>(IP Publique Client 2)"]

    subgraph MIKROTIK ["MIKROTIK (Serveur L2TP & NAT 1:1)"]
        WAN1
        WAN2 -- "dstnat -> 10.10.10.2" --> L2TP1_MT["Tunnel L2TP #1<br/>Local: 10.10.10.1"]
        WAN3 -- "dstnat -> 10.10.20.2" --> L2TP2_MT["Tunnel L2TP #2<br/>Local: 10.10.20.1"]
    end

    L2TP1_MT <==>|"Session L2TP #1 (User: opn-wan2)"| L2TP1_OPN["Interface WAN_PUB1<br/>IP: 10.10.10.2"]
    L2TP2_MT <==>|"Session L2TP #2 (User: opn-wan3)"| L2TP2_OPN["Interface WAN_PUB2<br/>IP: 10.10.20.2"]

    subgraph OPNSENSE ["OPNSENSE (Client Multi-L2TP & Pare-feu)"]
        L2TP1_OPN -- "NAT / Port Forward" --> VLAN10["VLAN 10<br/>Machines / VMs Groupe 1"]
        L2TP2_OPN -- "NAT / Port Forward" --> VLAN20["VLAN 20<br/>Machines / VMs Groupe 2"]
    end
```

---

## 2. Plan d'Adressage IP

| Équipement / Lien     | Interface / Session | Adresse IP         | Rôle                                       |
| :-------------------- | :------------------ | :----------------- | :----------------------------------------- |
| **MikroTik (WAN)**    | `ether1` (WAN 1)    | `203.0.113.1/29`   | IP principale MikroTik & terminaison L2TP  |
| **MikroTik (WAN)**    | `ether1` (WAN 2)    | `203.0.113.2/29`   | IP publique dédiée au Tunnel L2TP #1       |
| **MikroTik (WAN)**    | `ether1` (WAN 3)    | `203.0.113.3/29`   | IP publique dédiée au Tunnel L2TP #2       |
| **Session L2TP #1**   | `opn-wan2`          | `10.10.10.1` ↔ `.2`| Transporte 100% du trafic de `203.0.113.2` |
| **Session L2TP #2**   | `opn-wan3`          | `10.10.20.1` ↔ `.2`| Transporte 100% du trafic de `203.0.113.3` |

---

## 3. Configuration MikroTik

### A. Déclaration des IP Publiques (`IP > Addresses`)

| Address            | Network       | Interface | Commentaire               |
| :----------------- | :------------ | :-------- | :------------------------ |
| `203.0.113.1/29`   | `203.0.113.0` | `ether1`  | WAN Principal MikroTik    |
| `203.0.113.2/29`   | `203.0.113.0` | `ether1`  | WAN Publique -> L2TP #1   |
| `203.0.113.3/29`   | `203.0.113.0` | `ether1`  | WAN Publique -> L2TP #2   |

### B. Profils et Utilisateurs L2TP (`PPP > Profiles` & `PPP > Secrets`)

| Menu MikroTik      | Nom               | Local Address | Remote Address | Service | Password     |
| :----------------- | :---------------- | :------------ | :------------- | :------ | :----------- |
| **PPP > Profiles** | `prof-l2tp-wan2`  | `10.10.10.1`  | `10.10.10.2`   | -       | -            |
| **PPP > Profiles** | `prof-l2tp-wan3`  | `10.10.20.1`  | `10.10.20.2`   | -       | -            |
| **PPP > Secrets**  | `opn-wan2`        | *(via profil)*| *(via profil)* | `l2tp`  | `SecretPass2`|
| **PPP > Secrets**  | `opn-wan3`        | *(via profil)*| *(via profil)* | `l2tp`  | `SecretPass3`|

### C. Redirection intégrale du trafic WAN vers chaque tunnel (`IP > Firewall > NAT`)

> ⚠️ **Important :** Ne pas toucher à `203.0.113.1` pour conserver l'accès au MikroTik et la terminaison L2TP.

| Rôle                               | Chain    | Dst. Address  | Src. Address  | Action    | To Addresses  |
| :--------------------------------- | :------- | :------------ | :------------ | :-------- | :------------ |
| Tout trafic WAN 2 → Tunnel L2TP #1 | `dstnat` | `203.0.113.2` | -             | `dst-nat` | `10.10.10.2`  |
| Tout trafic WAN 3 → Tunnel L2TP #2 | `dstnat` | `203.0.113.3` | -             | `dst-nat` | `10.10.20.2`  |
| Sortie NAT Tunnel #1 → WAN 2       | `srcnat` | -             | `10.10.10.2`  | `src-nat` | `203.0.113.2` |
| Sortie NAT Tunnel #2 → WAN 3       | `srcnat` | -             | `10.10.20.2`  | `src-nat` | `203.0.113.3` |

### D. Pare-feu MikroTik (`IP > Firewall > Filter Rules`)

| Ordre | Rôle                         | Chain     | Protocol   | Dst. Port | Connection NAT State | Action   |
| :---- | :--------------------------- | :-------- | :--------- | :-------- | :------------------- | :------- |
| **1** | Autoriser connexions L2TP    | `input`   | `17 (udp)` | `1701`    | -                    | `accept` |
| **2** | Autoriser trafic NAT entrant | `forward` | -          | -         | `dstnat`             | `accept` |
| **3** | Autoriser trafic sortant OPN | `forward` | -          | -         | `new,established`    | `accept` |

---

## 4. Configuration OPNsense (2 Clients L2TP distincts)

### A. Création des 2 liens Point-à-Point (`Interfaces > Point-to-Point > Devices`)

| Périphérique | Link Type | Link Interface | Username   | Password      | Gateway (WAN 1 MikroTik) |
| :----------- | :-------- | :------------- | :--------- | :------------ | :----------------------- |
| `l2tp0`      | `L2TP`    | `WAN`          | `opn-wan2` | `SecretPass2` | `203.0.113.1`            |
| `l2tp1`      | `L2TP`    | `WAN`          | `opn-wan3` | `SecretPass3` | `203.0.113.1`            |

### B. Assignation des interfaces (`Interfaces > Assignments`)

| Device  | Nom d'interface | IPv4 Type | IP attribuée | Passerelle créée  | Block private networks |
| :------ | :-------------- | :-------- | :----------- | :---------------- | :--------------------- |
| `l2tp0` | `WAN_PUB1`      | `L2TP`    | `10.10.10.2` | `WAN_PUB1_GW`     | `Décoché`              |
| `l2tp1` | `WAN_PUB2`      | `L2TP`    | `10.10.20.2` | `WAN_PUB2_GW`     | `Décoché`              |

### C. NAT vers vos VLANs (`Firewall > NAT > Port Forward`)

> Chaque interface tunnel agit comme une IP publique indépendante. Vous pouvez rediriger les mêmes ports (ex: `443`) vers des VMs différentes selon l'interface d'arrivée.

| Interface d'arrivée | Protocol | Destination        | Dst. Port | Redirect Target IP | Redirect Port | VLAN de destination |
| :------------------ | :------- | :----------------- | :-------- | :----------------- | :------------ | :------------------ |
| `WAN_PUB1`          | `TCP`    | `WAN_PUB1 address` | `443`     | `10.20.10.50`      | `443`         | **VLAN 10** (VM 1)  |
| `WAN_PUB2`          | `TCP`    | `WAN_PUB2 address` | `443`     | `10.20.20.50`      | `443`         | **VLAN 20** (VM 2)  |
