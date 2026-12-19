# Architecture Multi-WAN L2TP (1 Interface MikroTik `ether1` ↔ OPNsense)

## 1. Schéma de l'Architecture

```mermaid
flowchart TD
    PHY["Routeur Physique (192.168.0.1)"] --- SW["Réseau / Switch 192.168.0.0/24"]
    SW --- MT["MIKROTIK (ether1)<br/>WAN 1 : 192.168.0.5 (MikroTik)<br/>WAN 2 : 192.168.0.6 -> 192.168.0.4<br/>WAN 3 : 192.168.0.7 -> 192.168.100.2"]
    SW --- OPN["OPNSENSE (WAN : 192.168.0.4)<br/>Passerelle : 192.168.0.5"]

    MT <==>|"Tunnel L2TP (192.168.100.0/30)<br/>192.168.100.1 <-> 192.168.100.2"| OPN

    OPN --> VLAN10["VLAN 10 (Sortie via 192.168.0.6)"]
    OPN --> VLAN20["VLAN 20 (Sortie via 192.168.0.7)"]
```

---

## 2. Adressage IP

| Équipement         | Interface          | Adresse IP         | Rôle                                         |
| :----------------- | :----------------- | :----------------- | :------------------------------------------- |
| **Routeur Physique**| LAN               | `192.168.0.1/24`   | Passerelle Internet                          |
| **MikroTik**       | `ether1`           | `192.168.0.5/24`   | IP MikroTik & Serveur L2TP                   |
| **MikroTik**       | `ether1`           | `192.168.0.6/24`   | IP WAN 2 → Redirigée vers `192.168.0.4`      |
| **MikroTik**       | `ether1`           | `192.168.0.7/24`   | IP WAN 3 → Redirigée vers `192.168.100.2`    |
| **OPNsense**       | `WAN`              | `192.168.0.4/24`   | IP principale OPNsense (GW: `192.168.0.5`)   |
| **Tunnel L2TP**    | `l2tp0` (`WAN_PUB2`)| `192.168.100.2/30` | IP tunnel OPNsense (Serveur: `192.168.100.1`)|

---

## 3. Configuration MikroTik (`ether1` uniquement)

### A. Adresses IP (`IP > Addresses`)

| Address          | Network       | Interface |
| :--------------- | :------------ | :-------- |
| `192.168.0.5/24` | `192.168.0.0` | `ether1`  |
| `192.168.0.6/24` | `192.168.0.0` | `ether1`  |
| `192.168.0.7/24` | `192.168.0.0` | `ether1`  |

### B. Tunnel L2TP (`PPP > Profiles` & `PPP > Secrets`)

| Menu               | Nom              | Local Address   | Remote Address  | Service | Password      |
| :----------------- | :--------------- | :-------------- | :-------------- | :------ | :------------ |
| **PPP > Profiles** | `prof-l2tp-wan3` | `192.168.100.1` | `192.168.100.2` | -       | -             |
| **PPP > Secrets**  | `opn-wan3`       | *(via profil)*  | *(via profil)*  | `l2tp`  | `SecretPass3` |

### C. Redirections NAT (`IP > Firewall > NAT`)

| Rôle                             | Chain    | Dst. Address  | Src. Address    | Action    | To Addresses    |
| :------------------------------- | :------- | :------------ | :-------------- | :-------- | :-------------- |
| Entrant WAN 2 → OPNsense         | `dstnat` | `192.168.0.6` | -               | `dst-nat` | `192.168.0.4`   |
| Sortant OPNsense → WAN 2         | `srcnat` | -             | `192.168.0.4`   | `src-nat` | `192.168.0.6`   |
| Entrant WAN 3 → Tunnel L2TP      | `dstnat` | `192.168.0.7` | -               | `dst-nat` | `192.168.100.2` |
| Sortant Tunnel L2TP → WAN 3      | `srcnat` | -             | `192.168.100.2` | `src-nat` | `192.168.0.7`   |

### D. Pare-feu (`IP > Firewall > Filter Rules`)

| Ordre | Rôle                         | Chain     | Protocol   | Dst. Port | Connection NAT State | Action   |
| :---- | :--------------------------- | :-------- | :--------- | :-------- | :------------------- | :------- |
| **1** | Autoriser le tunnel L2TP     | `input`   | `17 (udp)` | `1701`    | -                    | `accept` |
| **2** | Autoriser tout le trafic NAT | `forward` | -          | -         | `dstnat`             | `accept` |
| **3** | Autoriser trafic sortant OPN | `forward` | -          | -         | `new,established`    | `accept` |

---

## 4. Configuration OPNsense (`192.168.0.4`)

### A. Changer la passerelle WAN (`Interfaces > [WAN]`)

| Paramètre                | Valeur         |
| :----------------------- | :------------- |
| **IPv4 Address**         | `192.168.0.4/24`|
| **IPv4 Upstream Gateway**| `192.168.0.5` *(MikroTik)* |

### B. Client L2TP (`Interfaces > Point-to-Point > Devices`)

| Link Type | Link Interface | Username   | Password      | Gateway       |
| :-------- | :------------- | :--------- | :------------ | :------------ |
| `L2TP`    | `WAN`          | `opn-wan3` | `SecretPass3` | `192.168.0.5` |

### C. Redirection vers vos VLANs (`Firewall > NAT > Port Forward`)

| Interface d'arrivée | Destination        | Dst. Port | Redirect Target IP | Redirect Port | VLAN cible |
| :------------------ | :----------------- | :-------- | :----------------- | :------------ | :--------- |
| `WAN`               | `WAN address`      | `443`     | `192.168.10.50`    | `443`         | VLAN 10    |
| `WAN_PUB2` (`l2tp0`)| `WAN_PUB2 address` | `443`     | `192.168.20.50`    | `443`         | VLAN 20    |
