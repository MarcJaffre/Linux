# Architecture Multi-WAN L2TP sur Proxmox (`vmbr0`) : MikroTik ↔ OPNsense

## 1. Schéma d'Architecture

```mermaid
flowchart TD
    PHY["Routeur Physique / FAI<br/>192.168.0.1/24"] --- VMBR0["vmbr0 (Bridge Proxmox)"]

    subgraph MIKROTIK ["VM MIKROTIK (ether1 / bridge1)"]
        MT_WAN["IPs WAN sur vmbr0 :<br/>- 192.168.0.5/24 (MikroTik)<br/>- 192.168.0.6/24 (IP Pub 1)<br/>- 192.168.0.7/24 (IP Pub 2)"]
        L2TP_SRV["Serveur L2TP (UDP 1701)<br/>Local Address : 192.168.50.1"]
        MT_WAN --- L2TP_SRV
    end

    VMBR0 --- MT_WAN
    VMBR0 --- OPN_WAN["VM OPNsense : WAN (Physique)<br/>192.168.0.4/24 (GW: 192.168.0.5)"]

    L2TP_SRV <==>|"Tunnel #1 (opn-wan2)<br/>Remote IP : 192.168.50.2"| OPN_PUB1["OPNsense : WAN_PUB1 (l2tp0)<br/>IP : 192.168.50.2 (Porte 192.168.0.6)"]
    L2TP_SRV <==>|"Tunnel #2 (opn-wan3)<br/>Remote IP : 192.168.100.2"| OPN_PUB2["OPNsense : WAN_PUB2 (l2tp1)<br/>IP : 192.168.100.2 (Porte 192.168.0.7)"]

    subgraph OPNSENSE ["VM OPNSENSE (Pare-feu & NAT VLAN)"]
        OPN_WAN
        OPN_PUB1 -- "Port Forward" --> VLAN10["VLAN 10 (192.168.10.0/24)"]
        OPN_PUB2 -- "Port Forward" --> VLAN20["VLAN 20 (192.168.20.0/24)"]
    end
```

---

## 2. Plan d'Adressage IP

| Équipement / Lien     | Interface / Session | Adresse IP         | Rôle                                                 |
| :-------------------- | :------------------ | :----------------- | :--------------------------------------------------- |
| **Routeur Physique**  | LAN                 | `192.168.0.1/24`   | Passerelle Internet amont                            |
| **MikroTik (WAN)**    | `bridge1`           | `192.168.0.5/24`   | IP principale MikroTik & serveur L2TP                |
| **MikroTik (IP Pub 1)**| `bridge1`          | `192.168.0.6/24`   | Redirigée en 1:1 vers le Tunnel L2TP #1 (`50.2`)     |
| **MikroTik (IP Pub 2)**| `bridge1`          | `192.168.0.7/24`   | Redirigée en 1:1 vers le Tunnel L2TP #2 (`100.2`)    |
| **OPNsense (Physique)**| `WAN` (`vtnet0`)   | `192.168.0.4/24`   | Interface physique sur `vmbr0` (transport des tunnels)|
| **Session L2TP #1**   | `opn-wan2` (`l2tp0`)| `192.168.50.1` ↔ `.2`| Tunnel L2TP #1 (attribue `192.168.50.2` à OPNsense)  |
| **Session L2TP #2**   | `opn-wan3` (`l2tp1`)| `192.168.50.1` ↔ `100.2`| Tunnel L2TP #2 (attribue `192.168.100.2` à OPNsense)|

---

## 3. Configuration MikroTik (sur `bridge1`)

### A. Adresses IP (`IP > Addresses`)

| Address          | Network       | Interface | Commentaire                    |
| :--------------- | :------------ | :-------- | :----------------------------- |
| `192.168.0.5/24` | `192.168.0.0` | `bridge1` | IP MikroTik & Serveur L2TP     |
| `192.168.0.6/24` | `192.168.0.0` | `bridge1` | IP Publique 1 → Tunnel L2TP #1 |
| `192.168.0.7/24` | `192.168.0.0` | `bridge1` | IP Publique 2 → Tunnel L2TP #2 |

*(Note : Ne mettez pas `192.168.50.1/30` dans `IP > Addresses` si elle est déjà déclarée en `Local Address` dans votre profil PPP).*

### B. Profil et Utilisateurs L2TP (`PPP > Profiles` & `PPP > Secrets`)

| Menu MikroTik      | Name                 | Local Address   | Remote Address   | DNS Server      |
| :----------------- | :------------------- | :-------------- | :--------------- | :-------------- |
| **PPP > Profiles** | `ppp-prof-l2tp-wan2` | `192.168.50.1`  | `192.168.50.2`   | `192.168.50.1`  | 
| **PPP > Profiles** | `ppp-prof-l2tp-wan3` | `192.168.100.1` | `192.168.100.2`  | `192.168.100.1` | 


| Menu MikroTik      | Name                | Password      | Service | Local Address        | Remote Address  |
| :----------------- | :------------------ | :------------ | :------ | :------------------- | :-------------- |
| **PPP > Secrets**  | `opn-wan2`          | `SecretPass2` |  `l2tp` | `ppp-prof-l2tp-wan2` | `192.168.50.2`  |
| **PPP > Secrets**  | `opn-wan3`          | `SecretPass3` |  `l2tp` | `ppp-prof-l2tp-wan3` | `192.168.100.2` |


### C. Redirections NAT 1:1 (`IP > Firewall > NAT`)

| Rôle                               | Chain    | Dst. Address  | Src. Address    | Action    | To Addresses    |
| :--------------------------------- | :------- | :------------ | :-------------- | :-------- | :-------------- |
| Entrant IP Pub 1 → Tunnel L2TP #1  | `dstnat` | `192.168.0.6` | -               | `dst-nat` | `192.168.50.2`  |
| Sortant Tunnel L2TP #1 → IP Pub 1  | `srcnat` | -             | `192.168.50.2`  | `src-nat` | `192.168.0.6`   |
| Entrant IP Pub 2 → Tunnel L2TP #2  | `dstnat` | `192.168.0.7` | -               | `dst-nat` | `192.168.100.2` |
| Sortant Tunnel L2TP #2 → IP Pub 2  | `srcnat` | -             | `192.168.100.2` | `src-nat` | `192.168.0.7`   |

### D. Pare-feu MikroTik (`IP > Firewall > Filter Rules`)

| Ordre | Rôle                         | Chain     | Src. Address  | Protocol   | Dst. Port | Connection NAT State | Action   |
| :---- | :--------------------------- | :-------- | :------------ | :--------- | :-------- | :------------------- | :------- |
| **1** | Autoriser L2TP depuis OPN    | `input`   | `192.168.0.4` | `17 (udp)` | `1701`    | -                    | `accept` |
| **2** | Autoriser trafic NAT entrant | `forward` | -             | -          | -         | `dstnat`             | `accept` |
| **3** | Autoriser trafic sortant OPN | `forward` | -             | -          | -         | `new,established`    | `accept` |

---

## 4. Configuration OPNsense

### A. Interface WAN Physique (`Interfaces > [WAN]`) — *Sur `vmbr0`*

| Paramètre                 | Valeur                      |
| :------------------------ | :-------------------------- |
| **IPv4 Configuration**    | `Static IPv4`               |
| **IPv4 Address**          | `192.168.0.4/24`            |
| **IPv4 Upstream Gateway** | `192.168.0.1` *(Openwrt)*   |
| **Block private nets**   | `Décoché`                    |

### B. Sessions L2TP (`Interfaces > Point-to-Point > Devices`)

| Périphérique | Link Type | Link Interface | Username   | Password      | Gateway (MikroTik) |
| :----------- | :-------- | :------------- | :--------- | :------------ | :----------------- |
| `l2tp0`      | `L2TP`    | `WAN`          | `opn-wan2` | `SecretPass2` | `192.168.0.5`      |
| `l2tp1`      | `L2TP`    | `WAN`          | `opn-wan3` | `SecretPass3` | `192.168.0.5`      |

### C. Assignation des interfaces Tunnels (`Interfaces > Assignments`)

| Device  | Nom d'interface | IPv4 Type | IP attribuée par L2TP | Passerelle créée | Block private networks |
| :------ | :-------------- | :-------- | :-------------------- | :--------------- | :--------------------- |
| `l2tp0` | `WAN_PUB1`      | `L2TP`    | `192.168.50.2`        | `WAN_PUB1_GW`    | `Décoché`              |
| `l2tp1` | `WAN_PUB2`      | `L2TP`    | `192.168.100.2`       | `WAN_PUB2_GW`    | `Décoché`              |

### D. Redirection vers vos VLANs (`Firewall > NAT > Port Forward`)

| Interface d'arrivée | Destination        | Dst. Port | Redirect Target IP | Redirect Port | VLAN cible                    |
| :------------------ | :----------------- | :-------- | :----------------- | :------------ | :---------------------------- |
| `WAN_PUB1` (`l2tp0`)| `WAN_PUB1 address` | `443`     | `192.168.10.50`    | `443`         | **VLAN 10** (via `192.168.0.6`)|
| `WAN_PUB2` (`l2tp1`)| `WAN_PUB2 address` | `443`     | `192.168.20.50`    | `443`         | **VLAN 20** (via `192.168.0.7`)|

### E. Désactiver reply-to
Pare-feu > Paramètres > Avancé > Désactiver reply-to
