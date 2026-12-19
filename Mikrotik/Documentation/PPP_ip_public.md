# Architecture Production : Attribution IP Publique par IP Publique via L2TP (MikroTik ↔ OPNsense)

## 1. Schéma d'Architecture (Mermaid)

```mermaid
flowchart TD
    FAI["Opérateur / Internet<br/>Passerelle : 203.0.113.6/29"] --- BR

    subgraph MIKROTIK ["MIKROTIK (Interface : bridge + proxy-arp)"]
        BR["bridge (englobe ether1)<br/>IP MikroTik : 203.0.113.1/29"]
        L2TP_SRV["Serveur L2TP (UDP 1701)<br/>Routage pur (Zéro NAT)"]
        BR --- L2TP_SRV
    end

    L2TP_SRV <==>|"Session L2TP #1 (User: opn-pub1)<br/>Remote IP : 203.0.113.2"| OPN_WAN1["OPNsense WAN_PUB1<br/>Vraie IP Publique : 203.0.113.2"]
    L2TP_SRV <==>|"Session L2TP #2 (User: opn-pub2)<br/>Remote IP : 203.0.113.3"| OPN_WAN2["OPNsense WAN_PUB2<br/>Vraie IP Publique : 203.0.113.3"]

    subgraph OPNSENSE ["OPNSENSE (Pare-feu & NAT vers VLANs)"]
        OPN_WAN1 -- "Port Forward / 1:1 NAT" --> VLAN10["VLAN 10 (192.168.10.0/24)"]
        OPN_WAN2 -- "Port Forward / 1:1 NAT" --> VLAN20["VLAN 20 (192.168.20.0/24)"]
    end
```

---

## 2. Plan d'Adressage IP

| Équipement / Lien     | Interface / Session | Adresse IP          | Rôle                                              |
| :-------------------- | :------------------ | :------------------ | :------------------------------------------------ |
| **Passerelle FAI**    | Amont               | `203.0.113.6/29`    | Passerelle Internet de l'opérateur                |
| **MikroTik**          | `bridge`            | `203.0.113.1/29`    | IP publique propre au MikroTik & serveur L2TP     |
| **Lien Interco L2TP** | `bridge` ↔ `WAN`    | `192.168.50.0/30`   | Lien privé pour monter les sessions L2TP          |
| **Session L2TP #1**   | `opn-pub1`          | `203.0.113.2`       | Vraie IP publique livrée directement sur OPNsense |
| **Session L2TP #2**   | `opn-pub2`          | `203.0.113.3`       | Vraie IP publique livrée directement sur OPNsense |

---

## 3. Configuration MikroTik (IP par IP, sans Pool ni NAT)

### A. Interface `bridge` et Adresses (`Interfaces` & `IP > Addresses`)

> ⚠️ **Important :** Activer **`ARP: proxy-arp`** sur l'interface `bridge` pour que le MikroTik réponde aux requêtes ARP du FAI à la place des IP publiques livrées dans les tunnels L2TP.

| Menu / Interface  | Paramètre / Address | Valeur / Network  | Commentaire                                   |
| :---------------- | :------------------ | :---------------- | :-------------------------------------------- |
| **bridge**        | `ARP`               | `proxy-arp`       | Répond ARP pour les IP publiques en L2TP      |
| **IP > Addresses**| `203.0.113.1/29`    | `203.0.113.0`     | IP publique propre au MikroTik                |
| **IP > Addresses**| `192.168.50.1/30`   | `192.168.50.0`    | Lien de transport privé vers OPNsense         |

### B. Profil unique et Utilisateurs L2TP (`PPP > Profiles` & `PPP > Secrets`)

> Un seul profil suffit : chaque utilisateur déclare sa propre IP publique dans `Remote Address`.

| Menu MikroTik      | Nom             | Local Address | Remote Address | Service | Password      |
| :----------------- | :-------------- | :------------ | :------------- | :------ | :------------ |
| **PPP > Profiles** | `prof-l2tp-pub` | `203.0.113.1` | *(laisser vide)*| -      | -             |
| **PPP > Secrets**  | `opn-pub1`      | *(via profil)*| `203.0.113.2`  | `l2tp`  | `SecretPass1` |
| **PPP > Secrets**  | `opn-pub2`      | *(via profil)*| `203.0.113.3`  | `l2tp`  | `SecretPass2` |

### C. Pare-feu MikroTik (`IP > Firewall > Filter Rules`)

| Ordre | Rôle                         | Chain     | Src. Address    | Dst. Address    | Protocol   | Dst. Port | Action   |
| :---- | :--------------------------- | :-------- | :-------------- | :-------------- | :--------- | :-------- | :------- |
| **1** | Autoriser L2TP depuis OPN    | `input`   | `192.168.50.2`  | -               | `17 (udp)` | `1701`    | `accept` |
| **2** | Routage entrant IP Publique 1| `forward` | -               | `203.0.113.2`   | -          | -         | `accept` |
| **3** | Routage entrant IP Publique 2| `forward` | -               | `203.0.113.3`   | -          | -         | `accept` |
| **4** | Routage sortant IP Publique 1| `forward` | `203.0.113.2`   | -               | -          | -         | `accept` |
| **5** | Routage sortant IP Publique 2| `forward` | `203.0.113.3`   | -               | -          | -         | `accept` |

---

## 4. Configuration OPNsense

### A. Interface de transport (`Interfaces > [WAN]`)

| Paramètre                | Valeur                                   |
| :----------------------- | :--------------------------------------- |
| **IPv4 Configuration**   | `Static IPv4`                            |
| **IPv4 Address**         | `192.168.50.2/30`                        |
| **IPv4 Upstream Gateway**| `192.168.50.1` *(MikroTik)*              |

### B. Sessions L2TP (`Interfaces > Point-to-Point > Devices` & `Assignments`)

| Device  | Interface OPN | Username   | Password      | Gateway L2TP   | IP Publique reçue directement |
| :------ | :------------ | :--------- | :------------ | :------------- | :---------------------------- |
| `l2tp0` | `WAN_PUB1`    | `opn-pub1` | `SecretPass1` | `192.168.50.1` | **`203.0.113.2`**             |
| `l2tp1` | `WAN_PUB2`    | `opn-pub2` | `SecretPass2` | `192.168.50.1` | **`203.0.113.3`**             |

### C. NAT vers vos VLANs (`Firewall > NAT > Port Forward`)

| Interface d'arrivée | Destination        | Dst. Port | Redirect Target IP | Redirect Port | VLAN cible |
| :------------------ | :----------------- | :-------- | :----------------- | :------------ | :--------- |
| `WAN_PUB1`          | `WAN_PUB1 address` | `443`     | `192.168.10.50`    | `443`         | VLAN 10    |
| `WAN_PUB2`          | `WAN_PUB2 address` | `443`     | `192.168.20.50`    | `443`         | VLAN 20    |
