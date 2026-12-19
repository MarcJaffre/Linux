# Architecture Réseau : Routage d'IP Publiques (L2TP) & NAT par VLAN

## 1. Schéma d'Architecture (Mermaid)

```mermaid
flowchart TD
    INET["Internet / FAI<br/>IP Publiques (ex. 203.0.113.10/32)"] --> MT["MIKROTIK<br/>Serveur L2TP (10.10.10.1)<br/>Routage statique (sans NAT)"]
    PHY["Routeur Physique<br/>192.168.0.1/24"] --- MT
    PHY --- OPN

    MT <==>|"Tunnel L2TP (UDP 1701)<br/>10.10.10.1 <-> 10.10.10.2"| OPN["OPNSENSE<br/>Client L2TP (10.10.10.2)<br/>VIP + Port Forward / 1:1 NAT"]

    OPN --> VLAN10["VLAN 10<br/>VM Web (ex. 10.20.10.50)"]
    OPN --> VLAN20["VLAN 20<br/>VM Applicative (ex. 10.20.20.50)"]
```

---

## 2. Topologie et Adressage IP

| Équipement       | Rôle                          | Réseau / Interface WAN | IP Tunnel L2TP | Cible / Usage                   |
| :--------------- | :---------------------------- | :--------------------- | :------------- | :------------------------------ |
| Routeur Physique | Passerelle locale (Labo)      | `192.168.0.1/24`       | -              | Transport local du test L2TP    |
| MikroTik         | Serveur L2TP & Routeur amont  | `192.168.0.5/24`       | `10.10.10.1`   | Route les IP publiques vers OPN |
| OPNsense         | Client L2TP, Pare-feu & NAT   | `192.168.0.4/24`       | `10.10.10.2`   | VIP + NAT vers VLAN 10 / VLAN 20|

---

## 3. Configuration MikroTik (Routage sans NAT)

### A. Prérequis L2TP & Pare-feu (`IP > Firewall > Filter Rules`)

| Ordre | Rôle                     | Chain     | Src. Address  | Dst. Address      | Protocol   | Dst. Port | Connection NAT State | Action   |
| :---- | :----------------------- | :-------- | :------------ | :---------------- | :--------- | :-------- | :------------------- | :------- |
| **1** | Autoriser le tunnel L2TP | `input`   | `192.168.0.4` | -                 | `17 (udp)` | `1701`    | -                    | `accept` |
| **2** | Autoriser le ping tunnel | `input`   | `10.10.10.2`  | -                 | `1 (icmp)` | -         | -                    | `accept` |
| **3** | Transit IP publiques     | `forward` | -             | `203.0.113.10/32` | -          | -         | -                    | `accept` |

### B. Routes statiques (`IP > Routes`)

| Dst. Address      | Gateway      | Commentaire                         |
| :---------------- | :----------- | :---------------------------------- |
| `203.0.113.10/32` | `10.10.10.2` | Livrer l'IP publique à OPNsense     |
| `203.0.113.0/29`  | `10.10.10.2` | Exemple pour un bloc complet        |

### C. Nettoyage NAT MikroTik
* Supprimer les règles `dstnat` et `srcnat` vers `10.10.10.2` pour éviter le double NAT.

---

## 4. Configuration OPNsense (VIP, Retour & NAT VLAN)

### A. Virtual IPs (`Interfaces > Virtual IPs > Settings`)

| Mode       | Interface    | Network / Address | Description         |
| :--------- | :----------- | :---------------- | :------------------ |
| `IP Alias` | `TUNNEL_PPP` | `203.0.113.10/32` | IP publique routée  |

### B. Règle de retour (`Firewall > Rules > TUNNEL_PPP`)

| Action | Interface    | Protocol | Source | Destination | Gateway        | Description                     |
| :----- | :----------- | :------- | :----- | :---------- | :------------- | :------------------------------ |
| `Pass` | `TUNNEL_PPP` | `Any`    | `Any`  | `Any`       | `TUNNEL_PPP_GW`| Force le retour dans le tunnel  |

### C. NAT vers VLAN (`Firewall > NAT > Port Forward` ou `One-to-One`)

| Interface    | Destination       | Dst. Port | Redirect Target IP | Redirect Port | VLAN cible |
| :----------- | :---------------- | :-------- | :----------------- | :------------ | :--------- |
| `TUNNEL_PPP` | `203.0.113.10`    | `443`     | `10.20.10.50`      | `443`         | VLAN 10    |

---

## 5. Commandes de Vérification (RouterOS)

```routeros
/ppp active print
/ip route print where dst-address~"203.0.113"
/ping 10.10.10.2
```
