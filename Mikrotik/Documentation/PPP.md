# Architecture Réseau : Tunnel L2TP et Redirection NAT (MikroTik ↔ OPNsense)

## 1. Topologie et Adressage IP

| Équipement       | Rôle                          | Interface WAN                             | IP Tunnel L2TP |
| :--------------- | :---------------------------- | :---------------------------------------- | :------------- |
| Routeur Physique | Passerelle Internet (LAN)     | `192.168.0.1/24`                          | -              |
| MikroTik         | Serveur L2TP & Passerelle NAT | `192.168.0.5/24` (WAN) / `192.168.0.6/24` | `10.10.10.1`   |
| OPNsense         | Client L2TP                   | `192.168.0.4/24`                          | `10.10.10.2`   |

---

## 2. Configuration du Tunnel L2TP

### A. Sur MikroTik (Serveur L2TP - `192.168.0.5`)

1. **Profil PPP (`PPP > Profiles`) :**
   * **Name :** `profil-opnsense`
   * **Local Address :** `10.10.10.1`
   * **Remote Address :** `10.10.10.2`

2. **Utilisateur (`PPP > Secrets`) :**
   * **Name :** `opnsense`
   * **Password :** `motdepasse`
   * **Service :** `l2tp`
   * **Profile :** `profil-opnsense`

3. **Serveur L2TP (`PPP > Interface > L2TP Server`) :**
   * **Enabled :** Coché
   * **Default Profile :** `profil-opnsense`
   * **Use IPsec :** `no`

4. **Règles Pare-feu (`IP > Firewall > Filter Rules`) :**
   > ⚠️ **Ordre d'exécution :** Les règles sont lues de haut en bas. Ces deux règles doivent impérativement être placées **tout en haut de la liste** (avant toute règle `drop` bloquant le trafic WAN).

   * **Règle 1 : Autoriser l'établissement du tunnel L2TP**
     * *Rôle :* Permet à OPNsense (`192.168.0.4`) de joindre le service serveur L2TP du MikroTik via son interface WAN.
     * **Onglet General :**
       * **Chain :** `input` *(trafic destiné directement au routeur MikroTik)*
       * **Src. Address :** `192.168.0.4` *(limite l'accès uniquement au WAN d'OPNsense)*
       * **Protocol :** `17 (udp)` *(protocole de transport utilisé par L2TP)*
       * **Dst. Port :** `1701` *(port standard du serveur L2TP)*
     * **Onglet Action :**
       * **Action :** `accept`

   * **Règle 2 : Autoriser le ping (ICMP) à l'intérieur du tunnel**
     * *Rôle :* Permet à OPNsense (`10.10.10.2`) de pinger l'interface virtuelle du MikroTik (`10.10.10.1`) une fois le tunnel monté.
     * **Onglet General :**
       * **Chain :** `input` *(trafic destiné directement au routeur MikroTik)*
       * **Src. Address :** `10.10.10.2` *(IP virtuelle attribuée à OPNsense dans le tunnel)*
       * **Protocol :** `1 (icmp)` *(protocole utilisé pour les requêtes ping)*
     * **Onglet Action :**
       * **Action :** `accept`

---

### B. Sur OPNsense (Client L2TP - `192.168.0.4`)

1. **Connexion Point-à-Point (`Interfaces > Point-to-Point > Devices`) :**
   * **Link Type :** `L2TP`
   * **Link interface(s) :** Interface `WAN` (`192.168.0.4`)
   * **Username :** `opnsense`
   * **Password :** `motdepasse`
   * **Gateway :** `192.168.0.5`

2. **Assignation (`Interfaces > Assignments`) :**
   * Assigner `l2tp0` → Renommer en `TUNNEL_PPP`
   * Cocher **Enable Interface**
   * Décocher **Block private networks**

3. **Règle Pare-feu (`Firewall > Rules > TUNNEL_PPP`) :**
   * **Action :** `Pass` | **Protocol :** `Any` | **Source :** `Any` | **Destination :** `Any`

---

## 3. Redirection d'une IP WAN MikroTik vers `10.10.10.2`

### A. Ajout de l'IP WAN secondaire (`IP > Addresses`)
* **Address :** `192.168.0.6/24`
* **Interface :** Interface `WAN`

### B. Règles NAT (`IP > Firewall > NAT`)
1. **Destination NAT (Entrant) :**
   * **Chain :** `dstnat`
   * **Dst. Address :** `192.168.0.6`
   * **Action :** `dst-nat` → **To Addresses :** `10.10.10.2`

2. **Source NAT (Retour asymétrique) :**
   * **Chain :** `srcnat`
   * **Dst. Address :** `10.10.10.2`
   * **Action :** `masquerade`

### C. Règle de Transit (`IP > Firewall > Filter Rules`)
* **Chain :** `forward` | **Dst. Address :** `10.10.10.2` | **Action :** `accept` *(placée avant les règles Drop)*

---

## 4. Commandes de Vérification (RouterOS)

```routeros
# Vérifier les sessions L2TP actives
/ppp active print

# Tester le ping vers OPNsense dans le tunnel
/ping 10.10.10.2
```
