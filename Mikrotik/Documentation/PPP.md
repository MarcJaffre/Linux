# Fiche Technique : Serveur PPP (L2TP / PPPoE) — MikroTik & OPNsense

## 1. Topologie & Adressage du Lab

| Équipement / Rôle | Adresse IP | Interface | Détails |
| :--- | :--- | :--- | :--- |
| **Réseau du Lab (`vmbr0`)** | `192.168.0.0/24` | — | Pont réseau principal Proxmox |
| **Routeur principal** | `192.168.0.1` | — | Passerelle Internet / DNS |
| **Serveur PPP (MikroTik)** | `192.168.0.5` | `bridge1` (`ether1`) | Héberge les serveurs L2TP et PPPoE |
| **Client PPP (OPNsense)** | `192.168.0.4` | `em0` (WAN) | Monte le tunnel vers MikroTik |
| **Tunnel actif (`OPT5`)** | `192.168.0.50` – `.60` | `l2tp0` / `pppoe0` | Plage IP distribuée hors DHCP |

---

## 2. Configuration Serveur sur MikroTik (Winbox)

### Étape 1 — Activer le Proxy ARP sur le Bridge
> Permet aux machines du réseau `192.168.0.0/24` de joindre les IP attribuées aux tunnels.

* Ouvrir **Bridge** > double-cliquer sur **`bridge1`**.
* Onglet **General** > passer **ARP** sur **`proxy-arp`** > **OK**.

### Étape 2 — Créer le Pool d'adresses IP
* Ouvrir **IP > Pool** > cliquer sur **`+`**.
* **Name :** `POOL_LAN_0`
* **Addresses :** `192.168.0.50-192.168.0.60` > **OK**.

### Étape 3 — Créer le Profil PPP
* Ouvrir **PPP > Profiles** > cliquer sur **`+`**.
* **Name :** `PROF_0`
* **Local Address :** `192.168.0.5`
* **Remote Address :** `POOL_LAN_0`
* **DNS Server :** `192.168.0.1` > **OK**.

### Étape 4 — Créer le compte client (Secret)
* Ouvrir **PPP > Secrets** > cliquer sur **`+`**.
* **Name :** `opnsense`
* **Password :** `labpass`
* **Service :** `any`
* **Profile :** `PROF_0` > **OK**.

### Étape 5 — Activer le serveur (L2TP et/ou PPPoE)
* **Serveur L2TP :**
  * **PPP > Interface** > bouton **L2TP Server**.
  * Cocher **Enabled** > **Default Profile :** `PROF_0` > **OK**.
* **Serveur PPPoE :**
  * **PPP > PPPoE Servers** > cliquer sur **`+`**.
  * **Service Name :** `FAI_0` | **Interface :** `bridge1` | **Default Profile :** `PROF_0` > **OK**.

### Étape 6 — Figer l'interface serveur *(Optionnel)*
* **PPP > Interface** > **`+`** > **L2TP Server Binding** *(ou PPPoE Server Binding)*.
* **Name :** `l2tp-opnsense` | **User :** `opnsense` > **OK**.

---

## 3. Configuration Client sur OPNsense

### Étape 1 — Créer le périphérique Point-à-Point
* Ouvrir **Interfaces > Point-à-Point > Appareils** > cliquer sur **`+`**.
* **Type de lien :** `L2TP` *(ou `PPPoE`)*
* **Interface(s) de lien :** `em0`
* **Description :** `L2TP_MIKROTIK`
* **Nom d'utilisateur :** `opnsense`
* **Mot de passe :** `labpass`
* **Adresse IP locale :** `192.168.0.4` *(L2TP uniquement)*
* **Adresse IP distante :** `192.168.0.5` *(L2TP uniquement)*
* Cliquer sur **Enregistrer**.

### Étape 2 — Assigner et activer l'interface
* Ouvrir **Interfaces > Affectations** > ajouter **`l2tp0`** (`OPT5`) > **Enregistrer**.
* Ouvrir **Interfaces > [OPT5]** :
  * Cocher **Activer l'interface**.
  * Décocher **Bloquer les réseaux privés** et **Bloquer les adresses bogon**.
  * Laisser **Type de configuration IPv4** sur **`Aucun`**.
  * Cocher **Politique de passerelle dynamique**. (Très important)

* Cliquer sur **Sauvegarder** puis **Appliquer les changements**.

---

## 4. Commandes rapides RouterOS (Terminal)

    /interface bridge set bridge1 arp=proxy-arp
    /ip pool add name=POOL_LAN_0 ranges=192.168.0.50-192.168.0.60
    /ppp profile add name=PROF_0 local-address=192.168.0.5 remote-address=POOL_LAN_0 dns-server=192.168.0.1
    /ppp secret add name=opnsense password=labpass service=any profile=PROF_0
    /interface l2tp-server server set enabled=yes default-profile=PROF_0
    /interface pppoe-server server add service-name=FAI_0 interface=bridge1 default-profile=PROF_0 disabled=no

---

## 5. Vérifications

| Outil | Menu de contrôle | Résultat attendu |
| :--- | :--- | :--- |
| **Winbox (MikroTik)** | `PPP > Active Connections` | Session `opnsense` active avec IP `192.168.0.60` |
| **OPNsense** | `Interfaces > Vue d'ensemble` | Interface `OPT5 (l2tp0)` en vert (**up**) avec IP `192.168.0.60/32` |
