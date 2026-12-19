# Architecture Production : Routage d'IP Publiques via L2TP (MikroTik ↔ OPNsense)

## 1. Schéma d'Architecture

```mermaid
flowchart TD
    FAI["Opérateur / Internet<br/>Passerelle : 203.0.113.6/29"] --- BR

    subgraph MIKROTIK ["MIKROTIK (bridge1 + proxy-arp | Zéro NAT)"]
        BR["Interface : bridge1<br/>IP MikroTik : 203.0.113.1/29<br/>Lien Interco : 192.168.50.1/30"]
        L2TP_SRV["Serveur L2TP (UDP 1701)"]
        BR --- L2TP_SRV
    end

    BR --- OPN_TRANSIT["OPNsense WAN (Transport)<br/>192.168.50.2/30"]
    L2TP_SRV <==>|"Tunnel #1 (opn-pub1)<br/>Remote IP : 203.0.113.2"| OPN_WAN1["OPNsense WAN_PUB1<br/>IP Publique : 203.0.113.2"]
    L2TP_SRV <==>|"Tunnel #2 (opn-pub2)<br/>Remote IP : 203.0.113.3"| OPN_WAN2["OPNsense WAN_PUB2<br/>IP Publique : 203.0.113.3"]

    subgraph OPNSENSE ["OPNSENSE (Pare-feu & NAT VLAN)"]
        OPN_TRANSIT
        OPN_WAN1 -- "NAT / Port Forward" --> VLAN10["VLAN 10 (192.168.10.0/24)"]
        OPN_WAN2 -- "NAT / Port Forward" --> VLAN20["VLAN 20 (192.168.20.0/24)"]
    end
```


```flowchart LR
    FAI["Internet / FAI<br/>Passerelle : 203.0.113.6"] --- EXT

    subgraph MIKROTIK ["MIKROTIK (Interface : bridge1)"]
        EXT["IP Externe (WAN)<br/>203.0.113.1/29"]
        INT["IP Interne (Derrière MikroTik)<br/>192.168.50.1/30"]
        L2TP["Serveur L2TP<br/>Local IP : 192.168.50.1"]
        EXT --- INT --- L2TP
    end

    INT --- OPN_WAN["OPNsense WAN (Transport)<br/>192.168.50.2/30"]
    L2TP <==>|"Tunnel #1 (Remote: 203.0.113.2)"| OPN_PUB1["OPNsense WAN_PUB1<br/>203.0.113.2"]
    L2TP <==>|"Tunnel #2 (Remote: 203.0.113.3)"| OPN_PUB2["OPNsense WAN_PUB2<br/>203.0.113.3"]
```

---

## 2. Plan d'Adressage IP

| Équipement / Lien     | Interface / Session | Adresse IP       | Rôle                                                 |
| :-------------------- | :------------------ | :--------------- | :--------------------------------------------------- |
| **Passerelle FAI**    | Amont               | `203.0.113.6/29` | Passerelle Internet de l'opérateur                   |
| **MikroTik**          | `bridge1`           | `203.0.113.1/29` | IP publique du MikroTik & serveur L2TP               |
| **Lien Interco L2TP** | `bridge1` ↔ `WAN`   | `192.168.50.0/30`| Lien privé de transport (`.1` MikroTik / `.2` OPN)   |
| **Session L2TP #1**   | `opn-pub1`          | `203.0.113.2`    | Vraie IP publique 1 livrée directement sur OPNsense  |
| **Session L2TP #2**   | `opn-pub2`          | `203.0.113.3`    | Vraie IP publique 2 livrée directement sur OPNsense  |

---

## 3. Configuration MikroTik (Routage pur, IP par IP)

### A. Interface `bridge1` et Adresses (`Interfaces` & `IP > Addresses`)

> ⚠️ **Règle d'or :** Ne déclarez **jamais** les IP publiques d'OPNsense (`203.0.113.2` et `.3`) dans `IP > Addresses` sur le MikroTik, sinon il gardera le trafic pour lui au lieu de l'envoyer dans le tunnel.

| Menu / Interface   | Paramètre / Address | Valeur / Network | Commentaire                                    |
| :----------------- | :------------------ | :--------------- | :--------------------------------------------- |
| **Interfaces**     | `bridge1` → `ARP`   | `proxy-arp`      | Répond ARP au FAI pour les IP dans les tunnels |
| **IP > Addresses** | `203.0.113.1/29`    | `203.0.113.0`    | IP publique propre au MikroTik                 |
| **IP > Addresses** | `192.168.50.1/30`   | `192.168.50.0`   | Lien de transport privé vers OPNsense          |

### B. Profil et Utilisateurs L2TP (`PPP > Profiles` & `PPP > Secrets`)

| Menu MikroTik      | Nom             | Local Address | Remote Address   | Service | Password      |
| :----------------- | :-------------- | :------------ | :--------------- | :------ | :------------ |
| **PPP > Profiles** | `prof-l2tp-pub` | `203.0.113.1` | *(laisser vide)* | -       | -             |
| **PPP > Secrets**  | `opn-pub1`      | *(via profil)*| `203.0.113.2`    | `l2tp`  | `SecretPass1` |
| **PPP > Secrets**  | `opn-pub2`      | *(via profil)*| `203.0.113.3`    | `l2tp`  | `SecretPass2` |

### C. Pare-feu MikroTik (`IP > Firewall > Filter Rules`)

| Ordre | Rôle                          | Chain     | Src. Address   | Dst. Address  | Protocol   | Dst. Port | Action   |
| :---- | :---------------------------- | :-------- | :------------- | :------------ | :--------- | :-------- | :------- |
| **1** | Autoriser L2TP depuis OPN     | `input`   | `192.168.50.2` | -             | `17 (udp)` | `1701`    | `accept` |
| **2** | Routage entrant IP Publique 1 | `forward` | -              | `203.0.113.2` | -          | -         | `accept` |
| **3** | Routage entrant IP Publique 2 | `forward` | -              | `203.0.113.3` | -          | -         | `accept` |
| **4** | Routage sortant IP Publique 1 | `forward` | `203.0.113.2`  | -             | -          | -         | `accept` |
| **5** | Routage sortant IP Publique 2 | `forward` | `203.0.113.3`  | -             | -          | -         | `accept` |

---

## 4. Configuration OPNsense

### A. Interface de transport (`Interfaces > [WAN]`)

| Paramètre                 | Valeur                      |
| :------------------------ | :-------------------------- |
| **IPv4 Configuration**    | `Static IPv4`               |
| **IPv4 Address**          | `192.168.50.2/30`           |
| **IPv4 Upstream Gateway** | `192.168.50.1` *(MikroTik)* |

### B. Sessions L2TP (`Interfaces > Point-to-Point > Devices` & `Assignments`)

| Device  | Interface OPN | Username   | Password      | Gateway L2TP   | IP Publique reçue |
| :------ | :------------ | :--------- | :------------ | :------------- | :---------------- |
| `l2tp0` | `WAN_PUB1`    | `opn-pub1` | `SecretPass1` | `192.168.50.1` | `203.0.113.2`     |
| `l2tp1` | `WAN_PUB2`    | `opn-pub2` | `SecretPass2` | `192.168.50.1` | `203.0.113.3`     |

### C. NAT vers vos VLANs (`Firewall > NAT > Port Forward`)

| Interface | Destination        | Dst. Port | Redirect Target IP | Redirect Port | VLAN cible |
| :-------- | :----------------- | :-------- | :----------------- | :------------ | :--------- |
| `WAN_PUB1`| `WAN_PUB1 address` | `443`     | `192.168.10.50`    | `443`         | VLAN 10    |
| `WAN_PUB2`| `WAN_PUB2 address` | `443`     | `192.168.20.50`    | `443`         | VLAN 20    |
