# Architecture Réseau : Tunnel L2TP et Redirection NAT (MikroTik ↔ OPNsense)

## 1. Schéma de l'Architecture

```text
                       +-----------------------+

                       |   Routeur Physique    |
                       |   192.168.0.1 / 24    |
                       +-----------+-----------+
                                   |
                         Réseau 192.168.0.0/24
               +-------------------+-------------------+

               |                                       |
               v                                       v
+------------------------------+        +------------------------------+

|          MIKROTIK            |        |           OPNSENSE           |
|       (Serveur L2TP)         |        |        (Client L2TP)         |
|                              |        |                              |
|  WAN 1 : 192.168.0.5         |        |  WAN   : 192.168.0.4         |
|  WAN 2 : 192.168.0.6 (NAT) --+---+    |                              |
|                              |   |    |                              |
|  Tunnel L2TP : 10.10.10.1    |===|====|==> Tunnel L2TP : 10.10.10.2  |
+------------------------------+   |    +------------------------------+
                                   |                   ^
                                   +-------------------+
                                     Redirection NAT 1:1
                                  (192.168.0.6 -> 10.10.10.2)
```

---

## 2. Topologie et Adressage IP

| Équipement       | Rôle                          | Interface WAN                             | IP Tunnel L2TP |
| :--------------- | :---------------------------- | :---------------------------------------- | :------------- |
| Routeur Physique | Passerelle Internet (LAN)     | `192.168.0.1/24`                          | -              |
| MikroTik         | Serveur L2TP & Passerelle NAT | `192.168.0.5/24` (WAN) / `192.168.0.6/24` | `10.10.10.1`   |
| OPNsense         | Client L2TP                   | `192.168.0.4/24`                          | `10.10.10.2`   |

---

## 3. Configuration MikroTik (Serveur L2TP - `192.168.0.5`)

### A. Paramétrage du Serveur L2TP

| Menu MikroTik                     | Paramètre       | Valeur            |
| :-------------------------------- | :-------------- | :---------------- |
| **PPP > Profiles**                | Name            | `profil-opnsense` |
|                                   | Local Address   | `10.10.10.1`      |
|                                   | Remote Address  | `10.10.10.2`      |
| **PPP > Secrets**                 | Name            | `opnsense`        |
|                                   | Password        | `motdepasse`      |
|                                   | Service         | `l2tp`            |
|                                   | Profile         | `profil-opnsense` |
| **PPP > Interface > L2TP Server** | Enabled         | `Coché`           |
|                                   | Default Profile | `profil-opnsense` |
|                                   | Use IPsec       | `no`              |

### B. Règles Pare-feu (`IP > Firewall > Filter Rules`)

> ⚠️ **Logique de lecture :** MikroTik lit les règles de haut en bas et s'arrête à la première correspondance. Ces règles doivent être placées **tout en haut** (avant la règle finale `drop` par défaut).

| Ordre | Rôle                       | Chain     | Src. Address  | Dst. Address | Protocol   | Dst. Port | Action   |
| :---- | :------------------------- | :-------- | :------------ | :----------- | :--------- | :-------- | :------- |
| **1** | Autoriser le tunnel L2TP   | `input`   | `192.168.0.4` | -            | `17 (udp)` | `1701`    | `accept` |
| **2** | Autoriser le ping (Tunnel) | `input`   | `10.10.10.2`  | -            | `1 (icmp)` | -         | `accept` |
| **3** | Autoriser le transit NAT   | `forward` | -             | `10.10.10.2` | -          | -         | `accept` |

#### Détail logique et compréhension des règles

| Règle | Phase / Flux                      | Chain     | Pourquoi cette `Chain` ?                                                                  | Pourquoi ces filtres ?                                                                       | Comportement attendu                                                         |
| :---- | :-------------------------------- | :-------- | :---------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------- |
| **1** | **Montée du tunnel L2TP**         | `input`   | Le paquet cible le service L2TP hébergé directement sur le MikroTik.                      | `17 (udp)` + port `1701` = transport L2TP ; `192.168.0.4` = restreint à l'IP WAN d'OPNsense. | Autorise la négociation et l'ouverture du tunnel depuis OPNsense.             |
| **2** | **Ping dans le tunnel**           | `input`   | Le ping vise l'IP virtuelle `10.10.10.1`, qui appartient au MikroTik.                    | `1 (icmp)` = protocole ping ; `10.10.10.2` = limite aux requêtes venant d'OPNsense.          | Permet à OPNsense de pinger `10.10.10.1` à travers l'interface L2TP.         |
| **3** | **Transit après redirection NAT** | `forward` | Le `dstnat` réécrit la destination en `10.10.10.2` (OPNsense) : le flux traverse le MikroTik. | `Dst. Address: 10.10.10.2` cible le trafic déjà traduit vers l'équipement aval.             | Laisse passer vers OPNsense les flux entrants redirigés depuis `192.168.0.6`. |

---

## 4. Configuration OPNsense (Client L2TP - `192.168.0.4`)

### A. Connexion et Interface

| Menu OPNsense                         | Paramètre              | Valeur                 |
| :------------------------------------ | :--------------------- | :--------------------- |
| **Interfaces > Point-to-Point**       | Link Type              | `L2TP`                 |
|                                       | Link interface(s)      | `WAN` (`192.168.0.4`)  |
|                                       | Username               | `opnsense`             |
|                                       | Password               | `motdepasse`           |
|                                       | Gateway                | `192.168.0.5`          |
| **Interfaces > Assignments / TUNNEL** | Device / Description   | `l2tp0` → `TUNNEL_PPP` |
|                                       | Enable Interface       | `Coché`                |
|                                       | Block private networks | `Décoché`              |

### B. Règle Pare-feu (`Firewall > Rules > TUNNEL_PPP`)

| Action | Interface    | Protocol | Source | Destination | Description                  |
| :----- | :----------- | :------- | :----- | :---------- | :--------------------------- |
| `Pass` | `TUNNEL_PPP` | `Any`    | `Any`  | `Any`       | Autoriser le trafic L2TP/NAT |

---

## 5. Redirection IP WAN MikroTik vers `10.10.10.2`

### A. Ajout de l'IP WAN Secondaire (`IP > Addresses`)

| Address          | Network       | Interface |
| :--------------- | :------------ | :-------- |
| `192.168.0.6/24` | `192.168.0.0` | `WAN`     |

### B. Règles NAT (`IP > Firewall > NAT`)

| Rôle                       | Chain    | Dst. Address  | Action       | To Addresses | Logique                                                                                   |
| :------------------------- | :------- | :------------ | :----------- | :----------- | :---------------------------------------------------------------------------------------- |
| Redirection WAN → OPNsense | `dstnat` | `192.168.0.6` | `dst-nat`    | `10.10.10.2` | Traduit l'IP de destination `192.168.0.6` vers l'IP du tunnel OPNsense (`10.10.10.2`).    |
| Correction routage retour  | `srcnat` | `10.10.10.2`  | `masquerade` | -            | Masque l'IP source avec `10.10.10.1` pour forcer OPNsense à répondre via le tunnel L2TP.  |

---

## 6. Commandes de Vérification (RouterOS)

```routeros
# Vérifier les sessions L2TP actives
/ppp active print

# Tester le ping vers OPNsense dans le tunnel
/ping 10.10.10.2
```
