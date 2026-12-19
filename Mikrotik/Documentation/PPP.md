# Fiche Technique : Serveur PPP (L2TP / PPPoE) sur MikroTik + Client OPNsense

## 1. Topologie & Adressage du Lab

* **Réseau physique / virtuel (`vmbr0`) :** `192.168.0.0/24`
* **Routeur principal (Box / Asus) :** `192.168.0.1`
* **Serveur PPP (MikroTik CHR) :** `192.168.0.5` *(Interface `ether1` intégrée dans `bridge1`)*
* **Client PPP (OPNsense) :** `192.168.0.4` *(Interface WAN `em0`)*
* **Pool d'IP distribuées par le tunnel :** `192.168.0.50` à `192.168.0.60` *(plage libre hors DHCP)*

---

## 2. Configuration Serveur PPP sur MikroTik (Winbox)

### Étape 1 : Activer le Proxy ARP sur le Bridge
*Permet aux équipements du réseau `192.168.0.0/24` de joindre les adresses IP attribuées aux tunnels PPP.*
1. Aller dans **Bridge** ➔ double-cliquer sur **`bridge1`**.
2. Onglet **General** ➔ passer **ARP** sur **`proxy-arp`** ➔ **OK**.

### Étape 2 : Créer le Pool d'adresses IP
1. Aller dans **IP ➔ Pool** ➔ cliquer sur **`+`**.
2. **Name :** `POOL_LAN_0`
3. **Addresses :** `192.168.0.50-192.168.0.60` ➔ **OK**.

### Étape 3 : Créer le Profil PPP
1. Aller dans **PPP ➔ onglet Profiles** ➔ cliquer sur **`+`**.
2. **Name :** `PROF_0`
3. **Local Address :** `192.168.0.5` *(IP du MikroTik)*
4. **Remote Address :** `POOL_LAN_0`
5. **DNS Server :** `192.168.0.1` *(ou `1.1.1.1`)* ➔ **OK**.

### Étape 4 : Créer le compte client (Secret)
1. Aller dans **PPP ➔ onglet Secrets** ➔ cliquer sur **`+`**.
2. **Name :** `opnsense`
3. **Password :** `labpass`
4. **Service :** `any` *(compatible L2TP et PPPoE)*
5. **Profile :** `PROF_0` ➔ **OK**.

### Étape 5 : Activer le serveur (L2TP et/ou PPPoE)
* **Option A — Serveur L2TP (Couche 3 IP) :**
  1. Aller dans **PPP ➔ onglet Interface** ➔ cliquer sur le bouton **L2TP Server**.
  2. Cocher **Enabled**.
  3. **Default Profile :** `PROF_0` ➔ **OK**.
* **Option B — Serveur PPPoE (Couche 2 Ethernet) :**
  1. Aller dans **PPP ➔ onglet PPPoE Servers** ➔ cliquer sur **`+`**.
  2. **Service Name :** `FAI_0`
  3. **Interface :** `bridge1`
  4. **Default Profile :** `PROF_0` ➔ **OK**.

### Étape 6 : Figer l'interface serveur (Optionnel / Recommandé)
*Évite la création/suppression dynamique de l'interface lors des reconnexions.*
1. Aller dans **PPP ➔ onglet Interface** ➔ **`+`** ➔ **L2TP Server Binding** *(ou PPPoE Server Binding)*.
2. **Name :** `l2tp-opnsense` | **User :** `opnsense` ➔ **OK**.

### Équivalent en lignes de commande (Terminal RouterOS)
```routeros
/interface bridge set bridge1 arp=proxy-arp
/ip pool add name=POOL_LAN_0 ranges=192.168.0.50-192.168.0.60
/ppp profile add name=PROF_0 local-address=192.168.0.5 remote-address=POOL_LAN_0 dns-server=192.168.0.1
/ppp secret add name=opnsense password=labpass service=any profile=PROF_0
/interface l2tp-server server set enabled=yes default-profile=PROF_0
/interface pppoe-server server add service-name=FAI_0 interface=bridge1 default-profile=PROF_0 disabled=no
```

---

## 3. Configuration Client PPP sur OPNsense

### Étape 1 : Créer le périphérique Point-à-Point
1. Aller dans **Interfaces ➔ Point-à-Point ➔ Appareils** (*Devices*) ➔ cliquer sur **`+`**.
2. **Type de lien :** `L2TP` *(ou `PPPoE`)*
3. **Interface(s) de lien :** `em0` *(WAN)*
4. **Description :** `L2TP_MIKROTIK`
5. **Nom d'utilisateur :** `opnsense` | **Mot de passe :** `labpass`
6. *(Si L2TP uniquement)* **Adresse IP locale :** `192.168.0.4` | **Adresse IP distante :** `192.168.0.5`
7. **Enregistrer**.

### Étape 2 : Assigner et activer l'interface
1. Aller dans **Interfaces ➔ Affectations** (*Assignments*).
2. Ajouter le périphérique **`l2tp0`** (créé en tant que `OPT5`) ➔ **Enregistrer**.
3. Ouvrir **Interfaces ➔ [OPT5]** :
   * Cocher **Activer l'interface**.
   * **Bloquer les réseaux privés / bogons :** Décochés.
   * **Type de configuration IPv4 :** Laisser sur **`Aucun`** *(géré automatiquement par L2TP/PPPoE)*.
4. **Sauvegarder** puis **Appliquer les changements**.

---

## 4. Vérifications

| Outil | Menu de contrôle | Résultat attendu |
| :--- | :--- | :--- |
| **Winbox (MikroTik)** | `PPP ➔ Active Connections` | Session `opnsense` active avec IP `192.168.0.60` (ou `.50`). |
| **OPNsense** | `Interfaces ➔ Vue d'ensemble` | Interface `OPT5 (l2tp0)` en vert (**up**) avec IP `192.168.0.60/32`. |
