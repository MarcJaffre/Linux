-------------------------------------------------------------------------------------------
# <p align='center'> Multi-WAN L2TP : IP Publique OPNsense derrière MikroTik </p>
-------------------------------------------------------------------------------------------


## 1. Schéma d'Architecture (Mermaid)

```mermaid
flowchart TD
    PHY["Routeur Physique / FAI<br/>Passerelle : 192.168.0.1/24"] --- BR

    subgraph MIKROTIK ["MIKROTIK (Interface unique : bridge)"]
        BR["Interface : bridge (englobe ether1)"]
        WAN1["IP Publique 1 : 192.168.0.5/24<br/>(IP propre au MikroTik)"]
        WAN2["IP Publique 2 : 192.168.0.6/24<br/>(IP Publique d'OPNsense)"]
        WAN3["IP Publique 3 : 192.168.0.7/24<br/>(IP Publique Service / VLAN)"]
        TRANSIT_MT["Passerelle Interco : 192.168.50.1/30<br/>(sur bridge)"]
        L2TP_MT["Serveur L2TP : 192.168.100.1/30"]

        BR --- WAN1
        BR --- WAN2
        BR --- WAN3
        BR --- TRANSIT_MT
        WAN2 -- "NAT 1:1 (dstnat <-> srcnat)" --> TRANSIT_MT
        WAN3 -- "NAT 1:1 (dstnat <-> srcnat)" --> L2TP_MT
    end

    TRANSIT_MT --- TRANSIT_OPN["OPNsense WAN (192.168.50.2/30)<br/>Consomme l'IP Publique 192.168.0.6"]
    L2TP_MT <==>|"Tunnel L2TP (192.168.100.0/30)<br/>User: opn-wan3"| L2TP_OPN["OPNsense WAN_PUB2 (192.168.100.2/30)<br/>Consomme l'IP Publique 192.168.0.7"]

    subgraph OPNSENSE ["OPNSENSE (Pare-feu & NAT VLAN)"]
        TRANSIT_OPN --> VLAN10["VLAN 10 (192.168.10.0/24)<br/>Sortie Internet = 192.168.0.6"]
        L2TP_OPN --> VLAN20["VLAN 20 (192.168.20.0/24)<br/>Sortie Internet = 192.168.0.7"]
    end
```

---

## 2. Plan d'Adressage IP

| Équipement / Lien     | Interface / Session | Adresse IP / Masque          | Rôle                                                 |
| :-------------------- | :------------------ | :--------------------------- | :--------------------------------------------------- |
| **Routeur Physique**  | LAN                 | `192.168.0.1/24`             | Passerelle Internet amont                            |
| **MikroTik (IP 1)**   | `bridge`            | `192.168.0.5/24`             | IP publique du MikroTik & serveur L2TP               |
| **MikroTik (IP 2)**   | `bridge`            | `192.168.0.6/24`             | IP publique attribuée à OPNsense (via `192.168.50.2`)|
| **MikroTik (IP 3)**   | `bridge`            | `192.168.0.7/24`             | IP publique secondaire (via tunnel `192.168.100.2`)  |
| **Lien Interco**      | `bridge` ↔ `WAN`    | `192.168.50.0/30` (`.1`/`.2`)| Réseau privé sur le `bridge` pour porter `192.168.0.6`|
| **Session L2TP**      | `opn-wan3`          | `192.168.100.0/30` (`.1`/`.2`)| Tunnel L2TP pour porter `192.168.0.7`                |

---

## 3. Configuration MikroTik (sur `bridge`)

### A. Déclaration des IP (`IP > Addresses`)

| Address           | Network        | Interface | Commentaire                         |
| :---------------- | :------------- | :-------- | :---------------------------------- |
| `192.168.0.5/24`  | `192.168.0.0`  | `bridge`  | IP Publique 1 (MikroTik)            |
| `192.168.0.6/24`  | `192.168.0.0`  | `bridge`  | IP Publique 2 (OPNsense Principal)  |
| `192.168.0.7/24`  | `192.168.0.0`  | `bridge`  | IP Publique 3 (Tunnel L2TP)         |
| `192.168.50.1/30` | `192.168.50.0` | `bridge`  | Passerelle privée vers OPNsense     |

### B. Tunnel L2TP (`PPP > Profiles` & `PPP > Secrets`)

| Menu MikroTik      | Nom              | Local Address   | Remote Address  | Service | Password      |
| :----------------- | :--------------- | :-------------- | :-------------- | :------ | :------------ |
| **PPP > Profiles** | `prof-l2tp-wan3` | `192.168.100.1` | `192.168.100.2` | -       | -             |
| **PPP > Secrets**  | `opn-wan3`       | *(via profil)*  | *(via profil)*  | `l2tp`  | `SecretPass3` |

### C. Redirections NAT 1:1 (`IP > Firewall > NAT`)

| Rôle                               | Chain    | Dst. Address  | Src. Address    | Action    | To Addresses    |
| :--------------------------------- | :------- | :------------ | :-------------- | :-------- | :-------------- |
| Entrant IP Pub 2 → OPNsense        | `dstnat` | `192.168.0.6` | -               | `dst-nat` | `192.168.50.2`  |
| Sortant OPNsense → IP Pub 2        | `srcnat` | -             | `192.168.50.2`  | `src-nat` | `192.168.0.6`   |
| Entrant IP Pub 3 → Tunnel L2TP     | `dstnat` | `192.168.0.7` | -               | `dst-nat` | `192.168.100.2` |
| Sortant Tunnel L2TP → IP Pub 3     | `srcnat` | -             | `192.168.100.2` | `src-nat` | `192.168.0.7`   |

### D. Pare-feu MikroTik (`IP > Firewall > Filter Rules`)

| Ordre | Rôle                         | Chain     | Src. Address   | Protocol   | Dst. Port | Connection NAT State | Action   |
| :---- | :--------------------------- | :-------- | :------------- | :--------- | :-------- | :------------------- | :------- |
| **1** | Autoriser L2TP depuis OPN    | `input`   | `192.168.50.2` | `17 (udp)` | `1701`    | -                    | `accept` |
| **2** | Autoriser trafic NAT entrant | `forward` | -              | -          | -         | `dstnat`             | `accept` |
| **3** | Autoriser trafic sortant OPN | `forward` | -              | -          | -         | `new,established`    | `accept` |

---

## 4. Configuration OPNsense (`192.168.50.2`)

### A. Interface WAN Principale (`Interfaces > [WAN]`) — *Utilise l'IP Publique `192.168.0.6`*

| Paramètre                | Valeur                                      |
| :----------------------- | :------------------------------------------ |
| **IPv4 Configuration**   | `Static IPv4`                               |
| **IPv4 Address**         | `192.168.50.2/30`                           |
| **IPv4 Upstream Gateway**| `192.168.50.1` *(MikroTik sur `bridge`)*    |
| **Block private nets**   | `Décoché`                                   |

### B. Client L2TP (`Interfaces > Point-to-Point > Devices`) — *Utilise l'IP Publique `192.168.0.7`*

| Link Type | Link Interface | Username   | Password      | Gateway (MikroTik) |
| :-------- | :------------- | :--------- | :------------ | :----------------- |
| `L2TP`    | `WAN`          | `opn-wan3` | `SecretPass3` | `192.168.50.1`     |

### C. Assignation de l'interface Tunnel (`Interfaces > Assignments`)

| Device  | Nom d'interface | IPv4 Type | IP attribuée       | Passerelle créée | Block private networks |
| :------ | :-------------- | :-------- | :----------------- | :--------------- | :--------------------- |
| `l2tp0` | `WAN_PUB2`      | `L2TP`    | `192.168.100.2/30` | `WAN_PUB2_GW`    | `Décoché`              |

### D. Redirection vers vos VLANs (`Firewall > NAT > Port Forward`)

| Interface d'arrivée | Destination        | Dst. Port | Redirect Target IP | Redirect Port | VLAN cible                    |
| :------------------ | :----------------- | :-------- | :----------------- | :------------ | :---------------------------- |
| `WAN`               | `WAN address`      | `443`     | `192.168.10.50`    | `443`         | **VLAN 10** (via `192.168.0.6`)|
| `WAN_PUB2` (`l2tp0`)| `WAN_PUB2 address` | `443`     | `192.168.20.50`    | `443`         | **VLAN 20** (via `192.168.0.7`)|
