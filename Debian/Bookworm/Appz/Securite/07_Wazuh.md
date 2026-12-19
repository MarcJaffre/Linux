---------------------------------------------------------------------------------------------------------------------------
# <p align='center'> Installation et déploiement de Wazuh </p>
---------------------------------------------------------------------------------------------------------------------------
## I. Introduction
**Wazuh** est une plateforme de sécurité open source unifiée combinant les fonctionnalités d'un **SIEM** (*Security Information and Event Management*) et d'un **XDR** (*Extended Detection and Response*). Elle permet de superviser, détecter et répondre en temps réel aux menaces sur l'ensemble d'une infrastructure informatique (serveurs Windows et Linux, postes de travail, conteneurs et environnements cloud).

### Principales fonctionnalités

* **Analyse des journaux (Logs) :** Collecte et corrélation centralisée des événements de sécurité pour détecter les comportements suspects ou les tentatives d'intrusion.
* **Surveillance de l'intégrité des fichiers (FIM) :** Alerte immédiate en cas de modification, création ou suppression non autorisée sur des fichiers système ou des répertoires sensibles.
* **Détection des vulnérabilités :** Inventaire automatique des systèmes et logiciels installés afin d'identifier les failles connues (CVE) nécessitant un correctif.
* **Audit de conformité (SCA) :** Évaluation continue de la configuration des machines selon des référentiels de durcissement reconnus (ex. : *CIS Benchmarks*, RGPD, PCI-DSS).
* **Réponse active (*Active Response*) :** Exécution automatique de contre-mesures (blocage d'adresse IP dans le pare-feu, arrêt d'un processus malveillant) dès qu'une attaque est détectée.

### Architecture de la solution

Le déploiement de Wazuh repose sur quatre composants principaux :

1. **Wazuh Server :** Le moteur central qui reçoit, analyse et normalise les données envoyées par les machines surveillées.
2. **Wazuh Indexer :** Le moteur de recherche et d'archivage qui stocke et indexe les alertes générées.
3. **Wazuh Dashboard :** L'interface web permettant de visualiser les alertes, gérer les groupes d'agents et piloter les politiques de sécurité.
4. **Wazuh Agent :** Le programme léger installé sur chaque équipement à protéger pour remonter les informations de sécurité en temps réel.

---

> **Objectif de ce guide :** Cette documentation détaille les prérequis matériels et les étapes nécessaires pour déployer l'infrastructure centrale **Wazuh 5.0** ainsi que l'enregistrement des premiers agents.

<br />

---------------------------------------------------------------------------------------------------------------------------
## II.Prérequis matériels et logiciels
Avant de lancer le déploiement de **Wazuh 5.0**, assurez-vous que le serveur cible respecte les exigences ci-dessous (basées sur une installation tout-en-un *All-in-One* regroupant le Manager, l'Indexer et le Dashboard sur un même hôte).

### 1. Systèmes d'exploitation compatibles (64 bits)

L'installation centrale requiert un serveur vierge sous une distribution Linux 64 bits (`x86_64/AMD64` ou `AARCH64/ARM64`) avec les privilèges `root` (ou `sudo`) et une synchronisation horaire active (NTP / `chrony`) :

* **Ubuntu** : 24.04 LTS, 26.04 LTS
* **Red Hat Enterprise Linux (RHEL)** : 9, 10
* **Amazon Linux** : 2023

---

### 2. Dimensionnement matériel (CPU, RAM et stockage)

Les ressources requises dépendent du nombre d'agents supervisés (calculées pour une rétention des alertes de **90 jours**) :

| Nombre d'agents | vCPU | RAM | Espace disque recommandé |
| :--- | :--- | :--- | :--- |
| **1 à 25 agents** *(Minimum / Lab)* | 4 cœurs | 8 Go | 120 Go *(50 Go min. en lab)* |
| **26 à 50 agents** | 8 cœurs | 16 Go | 160 Go |
| **51 à 100 agents** | 8 cœurs | 16 Go | 230 Go |

*Note : La base de renseignement sur les menaces (Wazuh CTI) nécessite environ **15 à 20 Go** d'espace libre lors de son initialisation.*

---

### 3. Ports réseau à ouvrir (Pare-feu)

Pour assurer la communication entre les agents Wazuh 5.0, les administrateurs et les services internes, ouvrez uniquement les flux suivants :

| Port / Protocole | Direction | Source / Destination | Rôle |
| :--- | :--- | :--- | :--- |
| **443 / TCP** | Entrant | Postes d'administration | Accès à l'interface web **Wazuh Dashboard** (HTTPS) |
| **1517 / TCP** | Entrant | Agents Wazuh 5.0 | Enrôlement et transfert chiffré des événements |
| **55000 / TCP** | Local / Interne | Dashboard / API | API de gestion du **Wazuh Manager** *(écoute sur localhost en All-in-One)* |
| **1516 / TCP** | Entrant | Nœuds Workers *(si cluster)* | Communication interne entre nœuds du Manager |
| **9200 / TCP** | Local / Interne | Manager & Dashboard | API REST du **Wazuh Indexer** |
| **9300–9400 / TCP** | Local / Interne | Nœuds Indexer *(si cluster)* | Communication interne entre nœuds de l'Indexer |

<br />

---------------------------------------------------------------------------------------------------------------------------
## III. Installation du serveur central Wazuh 5.0 (Quickstart)

La méthode **Quickstart** permet de déployer automatiquement l'ensemble des composants centraux (**Wazuh Indexer**, **Wazuh Manager** et **Wazuh Dashboard**) sur un seul serveur en une dizaine de minutes via l'assistant d'installation officiel.

### 1. Lancer le script d'installation tout-en-un

Connectez-vous en `root` (ou avec un compte disposant de `sudo`) sur le serveur Linux cible, puis exécutez la commande suivante :

```bash
clear;
RELEASE="5.0.0"
wget -q https://packages.wazuh.com/production/5.x/installation-assistant/wazuh-install-"${RELEASE}".sh -O wazuh-install.sh;
bash ./wazuh-install.sh -a -id;
```

* **`-a` (`--all-in-one`)**            : Installe et configure automatiquement le Manager, l'Indexer et le Dashboard sur l'hôte local.
* **`-id` (`--install-dependencies`)** : Installe automatiquement les dépendances système manquantes requises par l'assistant.

> **Cas particulier (FQDN, NAT ou Load Balancer) :** Si vos agents doivent joindre le serveur Wazuh via un nom de domaine ou une adresse IP publique différente de l'IP locale du serveur, ajoutez l'option `-as <ADRESSE>` à la commande :
> ```bash
> bash ./wazuh-install-5.0.0.sh -a -id -as wazuh.mondomaine.local
> ```

---

### 2. Récupérer les identifiants d'administration
À la fin de l'exécution, l'assistant affiche dans le terminal l'URL d'accès ainsi que le mot de passe généré aléatoirement pour le compte `admin` :

```
grep '^WAZUH_INDEXER_ADMIN_PASSWORD=' /etc/wazuh-indexer/export/credentials.env | cut -d= -f2-
```

> **Conseil de sécurité :** Sauvegardez immédiatement ce mot de passe dans un gestionnaire sécurisé.

### 3. Accéder au Wazuh Dashboard

1. Ouvrez un navigateur web et rendez-vous à l'adresse `https://<ADRESSE_IP_SERVEUR>:443`.
2. Acceptez l'avertissement de sécurité lié au certificat auto-signé (ou installez votre propre certificat SSL par la suite).
3. Connectez-vous avec l'utilisateur **`admin`** et le mot de passe fourni à l'étape précédente.
4. L'interface vérifie automatiquement l'état de santé des services avant d'afficher le tableau de bord principal.

<br />

---------------------------------------------------------------------------------------------------------------------------
## III. Superviser le serveur
### A. Présentation
On doit créer un groupe dédié à Wazuh pour appliquer des règles qui provoque pas de bouclage analyse.

<img width="749" height="218" alt="image" src="https://github.com/user-attachments/assets/ed1f7dc7-2846-4299-8bf0-98661a324ffc" />

<img width="1511" height="300" alt="image" src="https://github.com/user-attachments/assets/94e4cd5d-7343-4098-ac4e-2ef11cbb7bed" />

<img width="1262" height="414" alt="image" src="https://github.com/user-attachments/assets/2bae6793-53f3-4bd5-a542-6ebb174cfa1b" />

<img width="1521" height="533" alt="image" src="https://github.com/user-attachments/assets/09d86ec6-c662-4143-b568-ef1127ad478c" />

```
eyJ2ZXIiOjEsImFkciI6IjEyNy4wLjAuMSIsInBpbiI6ImhKMzdCcmFPQ0Z6OWdRMHRZaDBIS1FSSEYxT0ZTamptc2Q2eU1PckFCVEUiLCJrZXkiOiJSQ1BKQkVKQTlpNVJGNXhidVI0VU8ybm1MbmE0d2tfYVZ5WTRLaWkzcVI4In0
```

<img width="1533" height="495" alt="image" src="https://github.com/user-attachments/assets/259cbc24-a382-4f81-8772-96689ebe9375" />

<img width="1551" height="353" alt="image" src="https://github.com/user-attachments/assets/463806d5-6557-446e-ae60-c4e1ce03527c" />


```
wget -qO /usr/share/keyrings/wazuh.asc https://packages.wazuh.com/key/GPG-KEY-WAZUH && chmod 644 /usr/share/keyrings/wazuh.asc && wget https://packages.wazuh.com/production/5.x/apt/pool/main/w/wazuh-agent/wazuh-agent_5.0.0_amd64.deb && d=$(mktemp -d) && chmod 755 $d && echo "deb [signed-by=/usr/share/keyrings/wazuh.asc] https://packages.wazuh.com/production/5.x/apt stable main" > $d/wazuh.list && echo "Dir::Etc::SourceList \"$d/wazuh.list\"; Dir::Etc::SourceParts \"$d/lists\"; Dir::State::Lists \"$d/lists\"; Dir::Cache \"$d\";" > $d/apt.conf && mkdir -m 755 $d/lists $d/lists/partial && apt-get update -qq -c $d/apt.conf && echo "$(apt-cache -c $d/apt.conf show wazuh-agent | awk -v f=/wazuh-agent_5.0.0_amd64.deb '/^Filename:/{x=substr($2,length($2)-length(f)+1)==f} /^$/{x=0} x&&/^SHA256:/{print $2}')  wazuh-agent_5.0.0_amd64.deb" | sha256sum -c --quiet && rm -rf $d && WAZUH_ENROLLMENT_TOKEN='eyJ2ZXIiOjEsImFkciI6IjEyNy4wLjAuMSIsInBpbiI6ImhKMzdCcmFPQ0Z6OWdRMHRZaDBIS1FSSEYxT0ZTamptc2Q2eU1PckFCVEUiLCJrZXkiOiJSQ1BKQkVKQTlpNVJGNXhidVI0VU8ybm1MbmE0d2tfYVZ5WTRLaWkzcVI4In0' WAZUH_AGENT_GROUP='wazuh' dpkg -i ./wazuh-agent_5.0.0_amd64.deb
```

<img width="1541" height="384" alt="image" src="https://github.com/user-attachments/assets/c9941e56-af55-417d-b158-bb7456fb33d8" />

```bash
clear;
systemctl daemon-reload;
systemctl enable wazuh-agent;
systemctl start  wazuh-agent;
systemctl status wazuh-agent;
```

<img width="1577" height="514" alt="image" src="https://github.com/user-attachments/assets/1e7c642b-12b2-46b2-afa1-0b3dc312c216" />

```
/usr/share/wazuh-indexer/tools/config.yml
/usr/share/wazuh-indexer/tools/wazuh-certs-tool.sh
/usr/share/wazuh-indexer/tools/wazuh-passwords-tool.sh
```
