# Architecture Production : Routage d'IP Publiques via L2TP (MikroTik ↔ OPNsense)

## 1. Schéma d'Architecture

```mermaid
flowchart TD
    FAI["Opérateur / Internet<br/>Passerelle : 203.0.113.6/29"] --- EXT

    subgraph MIKROTIK ["MIKROTIK (Interface : bridge1 + proxy-arp | Zéro NAT)"]
        EXT["WAN Externe<br/>203.0.113.1/29"]
        INT["Liaison Interco (/30)<br/>192.168.50.1/30"]
        L2TP_SRV["Serveur L2TP (UDP 1701)<br/>Profil : ppp-prof-l2tp-wan<br/>Local: 192.168.50.1 | Remote: 192.168.50.2"]
        EXT --- INT --- L2TP_SRV
    end

    INT ---|"Liaison physique 192.168.50.0/30"| OPN_TRANSIT["OPNsense : TRANSIT_MTK<br/>192.168.50.2/30"]
    L2TP_SRV <==>|"Session : l2tp-opn-ip1<br/>IP Publique : 203.0.113.2"| OPN_WAN1["OPNsense : WAN_IP1<br/>203.0.113.2"]
    L2TP_SRV <==>|"Session : l2tp-opn-ip2<br/>IP Publique : 203.0.113.3"| OPN_WAN2["OPNsense : WAN_IP2<br/>203.0.113.3"]

    subgraph OPNSENSE ["OPNSENSE (Pare-feu & NAT VLAN)"]
        OPN_TRANSIT
        OPN_WAN1 -- "Port Forward / 1:1 NAT" --> VLAN10["VLAN10_PROD (192.168.10.0/24)"]
        OPN_WAN2 -- "Port Forward / 1:1 NAT" --> VLAN20["VLAN20_APPS (192.168.20.0/24)"]
    end
```

---

## 2. Plan d'Adressage IP

| Équipement / Lien     | Interface / Nom     | Adresse IP        | Rôle                                                 |
| :-------------------- | :------------------ | :---------------- | :--------------------------------------------------- |
| **Passerelle FAI**    | Amont               | `203.0.113.6/29`  | Passerelle Internet de l'opérateur                   |
| **MikroTik (Externe)**| `bridge1`           | `203.0.113.1/29`  | IP publique propre au MikroTik                       |
| **MikroTik (Interne)**| `bridge1`           | `192.168.50.1/30` | Extrémité MikroTik de la liaison `/30` & serveur L2TP|
| **OPNsense (Interne)**| `TRANSIT_MTK`       | `192.168.50.2/30` | Extrémité OPNsense de la liaison `/30`               |
| **Session L2TP #1**   | `l2tp-opn-ip1`      | `203.0.113.2`     | Vraie IP publique 1 livrée sur `WAN_IP1`             |
| **Session L2TP #2**   | `l2tp-opn-ip2`      | `203.0.113.3`     | Vraie IP publique 2 livrée sur `WAN_IP2`             |

---

## 3. Configuration MikroTik (Routage pur, IP par IP)

### A. Interface `bridge1` et Adresses (`Interfaces` & `IP > Addresses`)

> ⚠️ **Règle d'or :** Ne déclarez **jamais** les IP publiques d'OPNsense (`203.0.113.2` et `.3`) dans `IP > Addresses` sur le MikroTik, sinon il gardera le trafic pour lui au lieu de l'envoyer dans le tunnel.

| Menu / Interface   | Paramètre / Address | Valeur / Network | Commentaire                                    |
| :----------------- | :------------------ | :--------------- | :--------------------------------------------- |
| **Interfaces**     | `bridge1` → `ARP`   | `proxy-arp`      | `[ARP] Répond au FAI pour les IP en L2TP`      |
| **IP > Addresses** | `203.0.113.1/29`    | `203.0.113.0`    | `[WAN] IP Publique MikroTik`                   |
| **IP > Addresses** | `192.168.50.1/30`   | `192.168.50.0`   | `[TRANSIT] Liaison /30 vers OPNsense`          |

### B. Profil et Utilisateurs L2TP (`PPP > Profiles` & `PPP > Secrets`)

| Menu MikroTik      | Nom                 | Local Address  | Remote Address | Service | Password      |
| :----------------- | :------------------ | :------------- | :------------- | :------ | :------------ |
| **PPP > Profiles** | `ppp-prof-l2tp-wan` | `192.168.50.1` | `192.168.50.2` | -       | -             |
| **PPP > Secrets**  | `l2tp-opn-ip1`      | *(via profil)* | `203.0.113.2`  | `l2tp`  | `SecretPass1` |
| **PPP > Secrets**  | `l2tp-opn-ip2`      | *(via profil)* | `203.0.113.3`  | `l2tp`  | `SecretPass2` |

### C. Pare-feu MikroTik (`IP > Firewall > Filter Rules`)

| Ordre | Commentaire                        | Chain     | Src. Address   | Dst. Address  | Protocol   | Dst. Port | Action   |
| :---- | :--------------------------------- | :-------- | :------------- | :------------ | :--------- | :-------- | :------- |
| **1** | `[L2TP] Autoriser tunnel OPNsense` | `input`   | `192.168.50.2` | -             | `17 (udp)` | `1701`    | `accept` |
| **2** | `[FWD] Entrant vers WAN_IP1`       | `forward` | -              | `203.0.113.2` | -          | -         | `accept` |
| **3** | `[FWD] Entrant vers WAN_IP2`       | `forward` | -              | `203.0.113.3` | -          | -         | `accept` |
| **4** | `[FWD] Sortant depuis WAN_IP1`     | `forward` | `203.0.113.2`  | -             | -          | -         | `accept` |
| **5** | `[FWD] Sortant depuis WAN_IP2`     | `forward` | `203.0.113.3`  | -             | -          | -         | `accept` |

---

## 4. Configuration OPNsense

### A. Interface de liaison `/30` (`Interfaces > [TRANSIT_MTK]`)

| Paramètre                 | Valeur                            |
| :------------------------ | :-------------------------------- |
| **Description**           | `TRANSIT_MTK`                     |
| **IPv4 Configuration**    | `Static IPv4`                     |
| **IPv4 Address**          | `192.168.50.2/30`                 |
| **IPv4 Upstream Gateway** | `GW_TRANSIT_MTK` (`192.168.50.1`) |

### B. Sessions L2TP (`Interfaces > Point-to-Point > Devices` & `Assignments`)

| Device  | Interface OPN | Gateway créée | Username       | Password      | Server / Gateway | IP Publique reçue |
| :------ | :------------ | :------------ | :------------- | :------------ | :--------------- | :---------------- |
| `l2tp0` | `WAN_IP1`     | `GW_WAN_IP1`  | `l2tp-opn-ip1` | `SecretPass1` | `192.168.50.1`   | `203.0.113.2`     |
| `l2tp1` | `WAN_IP2`     | `GW_WAN_IP2`  | `l2tp-opn-ip2` | `SecretPass2` | `192.168.50.1`   | `203.0.113.3`     |

### C. NAT vers vos VLANs (`Firewall > NAT > Port Forward`)

| Interface | Destination       | Dst. Port | Redirect Target IP | Redirect Port | VLAN cible    |
| :-------- | :---------------- | :-------- | :----------------- | :------------ | :------------ |
| `WAN_IP1` | `WAN_IP1 address` | `443`     | `192.168.10.50`    | `443`         | `VLAN10_PROD` |
| `WAN_IP2` | `WAN_IP2 address` | `443`     | `192.168.20.50`    | `443`         | `VLAN20_APPS` |
