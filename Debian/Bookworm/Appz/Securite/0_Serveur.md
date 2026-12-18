------------------------------------------------------------------------------------------------------------------------------
## <p align='center'> Déploiement du Serveur Central de Sécurité (Wazuh + Velociraptor) </p>
------------------------------------------------------------------------------------------------------------------------------
### I. Déploiement du Serveur Central de Sécurité sous Debian (Wazuh + Velociraptor)
#### A. Prérequis & Dimensionnement du Socle Debian
Avant de lancer l'installation, préparer une machine virtuelle ou un serveur physique sous **Debian 12 (Bookworm)** ou **Debian 13 (Trixie)** avec les caractéristiques suivantes :

* **Ressources matérielles** :
  * **CPU** : 4 vCPU minimum (8 vCPU recommandés au-delà de 25 agents)
  * **RAM** : 8 Go minimum (16 Go recommandés pour un parc de 50 à 150 machines)
  * **Stockage** : 120 Go SSD minimum (partitionnement LVM recommandé avec séparation de `/var` et options `noexec,nosuid,nodev` sur `/tmp`)

* **Réseau & Système** :
  * Adresse IP statique configurée (ex. `192.168.1.50`)
  * Résolution locale configurée dans `/etc/hosts` (ex. `192.168.1.50 soc-central.local soc-central`)
  * Synchronisation horaire NTP active (`timedatectl set-ntp true`)

    <br />

##### 1. Mise à jour initiale et paquets de base

```bash
apt update && apt full-upgrade -y
apt install -y curl wget gnupg apt-transport-https ca-certificates nftables fail2ban chrony sudo
```

---

##### 2. Durcissement Réseau Initial (`nftables`)

Verrouiller immédiatement les flux entrants du serveur central en approche **liste blanche (*Default Deny*)**, en n'autorisant que les ports strictement nécessaires à l'administration, à Wazuh et à Velociraptor :

| Port / Protocole | Service | Usage |
| -------------- | --------------------- | ------------------------------------------------------------------------- |
| **`22/tcp`**   | SSH                   | Administration système (à restreindre idéalement à l'IP d'administration) |
| **`443/tcp`**  | Wazuh Dashboard       | Interface web d'administration et de supervision                          |
| **`1514/tcp`** | Wazuh Manager         | Réception chiffrée des événements des agents                              |
| **`1515/tcp`** | Wazuh Authd           | Enrôlement automatique sécurisé des nouveaux agents                       |
| **`8000/tcp`** | Velociraptor Frontend | Communication chiffrée avec les agents DFIR                               |
| **`8889/tcp`** | Velociraptor GUI      | Interface web d'investigation numérique (à restreindre aux admins)        |


##### 3. Application de la configuration `nftables`

```bash
clear;

cat << 'EOF' > /etc/nftables.conf
#!/usr/sbin/nft -f
flush ruleset

table inet filter {
    chain input {
        type filter hook input priority 0; policy drop;

        iif "lo" accept
        ct state established,related accept
        icmp type echo-request limit rate 5/second accept

        # Administration SSH
        tcp dport 22 accept

        # Wazuh Dashboard & Communication Agents
        tcp dport { 443, 1514, 1515 } accept

        # Velociraptor Frontend & Console Web
        tcp dport { 8000, 8889 } accept
    }

    chain forward {
        type filter hook forward priority 0; policy drop;
    }

    chain output {
        type filter hook output priority 0; policy accept;
    }
}
EOF

systemctl enable --now nftables
nft list ruleset
```

---

#### 4. Déploiement de Wazuh (All-in-One)

L'assistant officiel installe et configure automatiquement les certificats TLS internes, **Wazuh Indexer**, **Wazuh Server (Manager)** et **Wazuh Dashboard** sur le même hôte.

```bash
mkdir -p /root/wazuh-deploy && cd /root/wazuh-deploy
curl -sO https://wazuh.com
bash ./wazuh-install.sh -a
```

> **Note** : Sur Debian 13 (Trixie) ou une version non encore listée officiellement, ajouter l'option `-i` (`bash ./wazuh-install.sh -a -i`) pour contourner la vérification stricte d'OS.

##### 5. Sécurisation post-installation
1. Sauvegarder immédiatement le mot de passe du compte `admin` généré dans l'archive `/root/wazuh-deploy/wazuh-install-files.tar` dans un coffre-fort chiffré, puis supprimer les fichiers temporaires du serveur.
2. Désactiver les mises à jour automatiques non maîtrisées de Wazuh pour éviter toute rupture lors d'un `apt upgrade` :
   ```bash
   sed -i 's/^deb /#deb /' /etc/apt/sources.list.d/wazuh.list
   apt update
   ```
3. Vérifier l'accès à l'interface web : `https://<IP_DU_SERVEUR>` (port `443`).

---

##### 6. Déploiement de Velociraptor (Serveur DFIR Natif)

Télécharger le binaire officiel Linux, générer la configuration TLS interne et créer un paquet `.deb` natif géré par `systemd`.

```bash
mkdir -p /root/velociraptor-deploy && cd /root/velociraptor-deploy

# Télécharger la dernière release officielle Linux amd64 depuis GitHub Velocidex
# (Adapter le numéro de version selon la dernière release disponible)
wget -O velociraptor https://github.com
chmod +x velociraptor

# Générer interactivement server.config.yaml et client.config.yaml
# Choix recommandés : Linux -> Self-Signed SSL -> IP/DNS du serveur -> GUI port 8889 -> Frontend port 8000 -> Créer un utilisateur admin
./velociraptor config generate -i

# Construire et installer le paquet Debian officiel (crée le service systemd et l'utilisateur dédié)
./velociraptor debian server --config ./server.config.yaml
dpkg -i velociraptor_server_*.deb

# Vérifier l'état du service
systemctl enable --now velociraptor_server
systemctl status velociraptor_server
```

> **Important** : Conserver précieusement `server.config.yaml` et `client.config.yaml` en lieu sûr. Le fichier `client.config.yaml` sera utilisé pour générer les agents Linux et Windows.

---

##### 7. Checklist de Validation du Socle Central

* [ ] Pare-feu `nftables` actif au démarrage avec politique `drop` par défaut (`systemctl is-active nftables`).
* [ ] Synchronisation horaire active (`chronyc tracking`).
* [ ] Services Wazuh opérationnels (`systemctl status wazuh-manager wazuh-indexer wazuh-dashboard`).
* [ ] Console web Wazuh accessible en HTTPS sur `https://<IP_DU_SERVEUR>:443`.
* [ ] Service Velociraptor actif (`systemctl status velociraptor_server`) et console accessible sur `https://<IP_DU_SERVEUR>:8889`.
* [ ] Fichiers d'installation sensibles (`wazuh-install-files.tar`, `server.config.yaml`) archivés hors du serveur dans un coffre chiffré.
