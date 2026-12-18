-----------------------------------------------------------------------------------------------------------------
## <p align='center'> Déploiement du Serveur Central de Sécurité  (Wazuh + Velociraptor) </p>
-----------------------------------------------------------------------------------------------------------------
## I. Serveur Linux
### A. Prérequis & Dimensionnement du Socle Debian

Avant de lancer l'installation, préparer une machine virtuelle ou un serveur physique sous **Debian 12 (Bookworm)** ou **Debian 13 (Trixie)** selon les spécifications suivantes :

#### 1. Ressources matérielles

| Composant    | Moins de 25 agents | Entre 50-150 agents    | Bonnes pratiques d'architecture                                                                             |
| ------------ | ------------------ | ---------------------- | ----------------------------------------------------------------------------------------------------------- |
| **CPU**      | **4 vCPU**         | **8 vCPU**             | Privilégier des cœurs dédiés pour l'indexation temps réel (Wazuh Indexer).                                  |
| **RAM**      | **8 Go**           | **16 Go**              | Allouer environ 50 % de la RAM disponible au tas JVM de Wazuh Indexer.                                      |
| **Stockage** | **120 Go SSD**     | **250 Go+ NVMe / SSD** | Partitionnement **LVM** avec séparation de `/var` (logs/index) et options `noexec,nosuid,nodev` sur `/tmp`. |

#### 2. Réseau & Système

| Paramètre                   | Valeur / Configuration attendue                                 | Exemple / Commande de référence                         |
| --------------------------- | --------------------------------------------------------------- | ------------------------------------------------------- |
| **Système d'exploitation**  | Debian 12 (Bookworm) ou Debian 13 (Trixie) minimal              | Installation sans interface graphique (SSH uniquement)  |
| **Adressage IP**            | Adresse IPv4 statique dédiée                                    | `192.168.1.50/24`                                       |
| **Résolution locale**       | Nom d'hôte FQDN déclaré dans `/etc/hosts`                       | `192.168.1.50 soc-central.local soc-central`            |
| **Synchronisation horaire** | Service NTP actif et synchronisé (critique pour la corrélation) | `timedatectl set-ntp true`                              |

#### 3. Mise à jour initiale et paquets de base

```bash
clear;
apt update;
apt full-upgrade -y;
apt install -y apt-transport-https;
apt install -y ca-certificates;
apt install -y chrony;
apt install -y curl;
apt install -y fail2ban;
apt install -y gawk;
apt install -y gnupg;
apt install -y libc6 libc6-dev;
apt install -y nftables;
apt install -y sudo;
apt install -y wget;
```

<br />

---

## 2. Durcissement Réseau Initial (`nftables`)

Verrouiller immédiatement les flux entrants du serveur central en approche **liste blanche (*Default Deny*)**, en n'autorisant que les ports strictement nécessaires à l'administration, à Wazuh et à Velociraptor :

| Port / Protocole | Service | Usage |
| ---------------- | --------------------- | -------------------------------------------------------------------------- |
| **`22/tcp`**     | SSH                   | Administration système (à restreindre idéalement à l'IP d'administration)  |
| **`443/tcp`**    | Wazuh Dashboard       | Interface web d'administration et de supervision                           |
| **`1514/tcp`**   | Wazuh Manager         | Réception chiffrée des événements des agents                               |
| **`1515/tcp`**   | Wazuh Authd           | Enrôlement automatique sécurisé des nouveaux agents                        |
| **`8000/tcp`**   | Velociraptor Frontend | Communication chiffrée avec les agents DFIR                                |
| **`8889/tcp`**   | Velociraptor GUI      | Interface web d'investigation numérique (à restreindre aux admins)         |

### Application de la configuration `nftables`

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
        ip6 nexthdr icmpv6 accept

        # Administration SSH
        tcp dport 22 accept

        # Wazuh Dashboard & Agents v5
        tcp dport { 443, 1517 } accept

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

systemctl restart nftables
nft list ruleset

```

---

## 3. Déploiement de Wazuh (All-in-One)

L'assistant officiel installe et configure automatiquement les certificats TLS internes, **Wazuh Indexer**, **Wazuh Server (Manager)** et **Wazuh Dashboard** sur le même hôte.

```bash
clear;
mkdir -p /root/wazuh-deploy && cd /root/wazuh-deploy;
wget -q https://packages.wazuh.com/production/5.x/installation-assistant/wazuh-install-5.0.0.sh -O wazuh-install.sh;
bash ./wazuh-install.sh -a;

tail -f /var/log/wazuh-install.log
```

```bash
clear;
grep '^WAZUH_INDEXER_ADMIN_PASSWORD=' /etc/wazuh-indexer/export/credentials.env | cut -d= -f2;
```

> **Note** : Sur Debian 13 (Trixie) ou une version non encore listée officiellement, ajouter l'option `-i` (`bash ./wazuh-install.sh -a -i`) pour contourner la vérification stricte d'OS.

### Sécurisation post-installation
1. Sauvegarder immédiatement le mot de passe du compte `admin` généré dans l'archive `/root/wazuh-deploy/wazuh-install-files.tar` dans un coffre-fort chiffré, puis supprimer les fichiers temporaires du serveur.
2. Désactiver les mises à jour automatiques non maîtrisées de Wazuh pour éviter toute rupture lors d'un `apt upgrade` :
   ```bash
   sed -i 's/^deb /#deb /' /etc/apt/sources.list.d/wazuh.list
   apt update
   ```
3. Vérifier l'accès à l'interface web : `https://<IP_DU_SERVEUR>` (port `443`).

---

## 4. Déploiement de Velociraptor (Serveur DFIR Natif)
Télécharger le binaire officiel Linux, générer la configuration TLS interne et créer un paquet `.deb` natif géré par `systemd`. Le FQDN est `sl-appz-01.lab.local`

```bash
clear;
mkdir -p /root/velociraptor-deploy && cd /root/velociraptor-deploy

# Télécharger la version linux-amd64-sumo-musl
wget -q https://github.com/Velocidex/velociraptor/releases/download/v0.77.4/velociraptor-v0.77.4-linux-amd64-sumo-musl.gz

# Extraire
gunzip velociraptor-v0.77.4-linux-amd64-sumo-musl.gz;

# Rename
mv velociraptor-v0.77.4-linux-amd64-sumo-musl velociraptor

# Bin
chmod +x velociraptor


# Générer interactivement server.config.yaml et client.config.yaml
# Choix recommandés : Linux -> Self-Signed SSL -> IP/DNS du serveur -> GUI port 8889 -> Frontend port 8000 -> Créer un utilisateur admin
./velociraptor config generate -i

# Construire et installer le paquet Debian officiel (crée le service systemd et l'utilisateur dédié)
./velociraptor debian server --config ./server.config.yaml
dpkg -i velociraptor-server-0.77.4.amd64.deb

# Vérifier l'état du service
systemctl enable --now velociraptor_server;
systemctl status velociraptor_server;
```



```bash
The datastore directory is where Velociraptor will store all files.

┃ Path to the datastore directory.
┃ The datastore directory is where Velociraptor will store all files.
┃ This should be located on a partitian large enough to contain all data you are likely to collect.
┃ Make sure there is sufficient disk space available!
┃ > [/opt/velociraptor]

  Path to the logs directory.
  Velociraptor will write logs to this directory. By default it resides within the datastore directory but you can place it anywhere.
  > [logs]

  Internal PKI Certificate Expiration
  By default internal certificates are issued for 1 year.

  If you expect this deployment to exist past one year you might
  consider extending the default validation.
     1 Year
     2 Years
     [10 Years]

  Use registry for client writeback?
  Traditionally Velociraptor uses files to store client state on all operating systems.

  You can instead use the registry on Windows. NOTE: It is your responsibility to ensure the registry keys used are properly secured!

  By default we use HKLM\SOFTWARE\Velocidex\Velociraptor
                                                              Yes     [No]
-----------------------------------------------------------------------------------------------------------------------------------------------

 This section configures the server's network parameters.

  What is the public DNS name of the Master Frontend?
  Clients will connect to the Frontend using this public name.
  > [sl-appz-01.lab.local]

  DNS Type
  In order for the server to be reachable from the internet, you must have DNS configured.
     [None - Configure DNS manually]
     NOIP
     CloudFlare

  Would you like to try the new experimental websocket comms?
  Websocket is a bidirectional low latency communication protocol supported by
  most modern proxies and load balancers. This method is more efficient and
  portable than plain HTTP. Be sure to test this in your environment.
                                  Yes     [No]

┃ Enter the frontend port to listen on.
┃ > 8000

  Enter the port for the GUI to listen on.
  > 8889
 Adding Admin User Number 0
 Enter an empty username or Ctrl-C to stop

┃ Username
┃ > [marc]

  Password
  > [admin]

Adding Admin User Number passe à 1.

----------------------------------------------------------------------
 Let's store the server configuration file.

 You will need this file to build the server deb package using: velociraptor --config server.config.yaml debian server
 You can derive the client configuration file                 : velociraptor --config server.config.yaml config client > client.config.yaml

┃ Name of file to write
┃ New File will be created
┃ > ./velociraptor-deploy/server.config.yaml

```

```bash
clear;
sed -i 's|bind_address:.*|bind_address: 0.0.0.0|g' server.config.yaml;

./velociraptor --config server.config.yaml config client > client.config.yaml;
./velociraptor --config server.config.yaml debian server --binary ./velociraptor;
dpkg -i velociraptor-server-0.77.4.amd64.deb
```

https://sl-appz-01.lab.local:8889 (marc : admin)

> **Important** : Conserver précieusement `server.config.yaml` et `client.config.yaml` en lieu sûr. Le fichier `client.config.yaml` sera utilisé pour générer les agents Linux et Windows.

---

## 5. Checklist de Validation du Socle Central

* [ ] Pare-feu `nftables` actif au démarrage avec politique `drop` par défaut (`systemctl is-active nftables`).
* [ ] Synchronisation horaire active (`chronyc tracking`).
* [ ] Services Wazuh opérationnels (`systemctl status wazuh-manager wazuh-indexer wazuh-dashboard`).
* [ ] Console web Wazuh accessible en HTTPS sur `https://<IP_DU_SERVEUR>:443`.
* [ ] Service Velociraptor actif (`systemctl status velociraptor_server`) et console accessible sur `https://<IP_DU_SERVEUR>:8889`.
* [ ] Fichiers d'installation sensibles (`wazuh-install-files.tar`, `server.config.yaml`) archivés hors du serveur dans un coffre chiffré.

--------------------------------------------


sudo -u velociraptor /usr/local/bin/velociraptor --config /etc/velociraptor/server.config.yaml config api_client --name wazuh-api --role api,artifact_writer,investigator /tmp/wazuh_api_client.yaml
