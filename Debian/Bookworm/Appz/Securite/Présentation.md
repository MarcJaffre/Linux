## <p align='center'> Architecture EDR / XDR Souveraine & Open-Source (Sans Cloud ni Abonnement) </p>

### 1. Philosophie & Objectifs d'Architecture

Cette architecture répond à un impératif de **souveraineté numérique, de maîtrise des coûts et d'auditabilité totale**. Contrairement aux solutions EDR commerciales hébergées dans des clouds propriétaires (soumises aux lois extraterritoriales et aux licences récurrentes), ce modèle repose exclusivement sur des **briques open-source et natives auto-hébergées (*On-Premise*)**.

#### Principes directeurs
* **Zéro dépendance Cloud**                        : Aucune télémétrie, aucun hash de fichier ni aucun journal système ne quitte le périmètre interne.
* **Défense en profondeur (*Defense in Depth*)**   : Combinaison de contrôles préventifs au niveau du noyau (liste blanche applicative, confinement MAC, eBPF) et de détection/réaction comportementale en temps réel.
* **Centralisation & Réponse automatisée**         : Un moteur central unique sous Linux corrèle les événements multi-OS (Linux et Windows) et orchestre le confinement réseau en cas d'alerte critique.
* **Industrialisation (*Infrastructure as Code*)** : Déploiement et durcissement reproductibles via **Ansible** et stratégies locales.

---

### 2. Vue d'Ensemble de l'Architecture

```text
+-----------------------------------------------------------------------------------+

|                        SERVEUR CENTRAL DE SÉCURITÉ (LINUX)                        |
|                                                                                   |
|   +-----------------------------------+   +-----------------------------------+   |
|   |        WAZUH (SIEM / XDR)         |   |       VELOCIRAPTOR (DFIR)         |   |
|   |  - Corrélation & Règles d'alerte  |   |  - Investigation forensique       |   |
|   |  - FIM (Intégrité des fichiers)   |   |  - Inspection mémoire / artefacts |   |
|   |  - Détection de vulnérabilités    |   |  - Chasse aux menaces (VQL)       |   |
|   |  - Orchestration Active Response  |   |                                   |   |
|   +-----------------+-----------------+   +-----------------+-----------------+   |
+---------------------|---------------------------------------|---------------------+
                      |                                       |
                      |     Flux chiffrés internes (TLS)      |
        +-------------+---------------------------------------+-------------+

        |                                                                   |
        v                                                                   v
+---------------------------------------+   +---------------------------------------+

|      ENDPOINTS / SERVEURS LINUX       |   |      ENDPOINTS / SERVEURS WINDOWS     |
|                                       |   |                                       |
|  - SELinux (Mode Enforcing / MAC)     |   |  - WDAC / AppLocker (Liste blanche)   |
|  - Tetragon ou Falco (Sondes eBPF)    |   |  - Sysmon (Télémétrie système)        |
|  - ClamAV + YARA (Analyse locale)     |   |  - YARA (Analyse fichiers via FIM)    |
|  - firewalld / nftables (Isolation)   |   |  - Pare-feu Windows (Isolation netsh) |
|  - Agents Wazuh & Velociraptor        |   |  - Agents Wazuh & Velociraptor        |
+---------------------------------------+   +---------------------------------------+
```

---

### 3. Détail des Briques Techniques

#### A. Cerveau Central & Investigation (Hébergé sur Linux / RHEL)

| Composant | Rôle exact | Fonctionnement souverain |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **Wazuh** *(Manager, Indexer, Dashboard)* | Cœur SIEM / XDR : collecte des journaux, corrélation des alertes, audit de conformité (CIS, ANSSI, NIS2), détection de CVE et déclenchement des ripostes (*Active Response*). | Auto-hébergé sur serveur Linux durci. Base de vulnérabilités mise à jour localement.                        |
| **Velociraptor** *(Serveur DFIR)*         | Investigation numérique approfondie et réponse à incident : interrogation en temps réel de la mémoire vive, des processus et des artefacts disque sur l'ensemble du parc.     | Binaire unique Go auto-hébergé avec certificats TLS internes. Activé à la demande lors d'alertes critiques. |

#### B. Couche de Protection des Serveurs Linux

| Composant | Niveau d'action | Rôle dans la défense |
| :--- | :--- | :--- |
| **SELinux** *(Enforcing)* | Noyau (MAC) | Confinement obligatoire des processus et services ; empêche tout accès fichier ou réseau hors contexte légitime. |
| **Tetragon** *(eBPF)* | Noyau (Temps réel) | Inspection directe des appels système (*syscalls*) via eBPF et blocage immédiat (`SIGKILL`) des exécutions ou accès sensibles non autorisés. |
| **Falco** *(eBPF)* | Noyau (Comportemental) | Détection en temps réel des anomalies système et des évasions de conteneurs (Docker / Podman), remontée JSON vers Wazuh. |
| **ClamAV + YARA** | Espace utilisateur | Analyse antivirus par signatures locales (`freshclam`) et détection de malwares/webshells par règles `.yar` déclenchées par le FIM Wazuh. |
| **firewalld / nftables** | Réseau | Filtrage strict en liste blanche et isolation automatique d'IP ou de conteneurs via l'*Active Response* Wazuh. |

#### C. Couche de Protection des Postes & Serveurs Windows

| Composant | Niveau d'action | Rôle dans la défense |
| :--- | :--- | :--- |
| **WDAC** *(App Control)* | Noyau Windows | Liste blanche d'exécution au niveau du noyau : bloque tout binaire, pilote ou script non signé avant son lancement (Event ID `3077`). |
| **AppLocker** | Espace utilisateur | Restriction granulaire par groupes d'utilisateurs et chemins (blocage des exécutions depuis `AppData`, `Téléchargements`, supports amovibles). |
| **Sysmon** | Système | Journalisation avancée des créations de processus, lignes de commande, connexions réseau par binaire et accès mémoire (`lsass.exe`). |
| **YARA** *(via FIM Wazuh)* | Fichiers | Scan automatique à la création/modification de fichiers dans les répertoires critiques à partir de règles `.yar` locales. |

---

### 4. Comparatif : Architecture Souveraine vs EDR Commercial Cloud

| Critère | Architecture Souveraine (Wazuh + eBPF/WDAC) | EDR Commercial Cloud (ex. SentinelOne) |
| :--- | :--- | :--- |
| **Coût de licence** | **0 €** (100 % open-source et fonctionnalités natives) | Élevé (abonnement annuel par poste/serveur) |
| **Souveraineté des données** | **Totale** (hébergement interne, zéro flux externe) | Dépendance cloud éditeur (soumis au *Cloud Act*) |
| **Auditabilité** | **100 % transparente** (règles XML, YAML, `.yar` ouvertes) | Boîte noire propriétaire |
| **Blocage préventif (Ransomwares)** | **Très élevé** (liste blanche noyau WDAC + confinement SELinux/Tetragon) | Très élevé (IA statique et comportementale) |
| **Prérequis de mise en œuvre** | Compétence système avancée & phase d'audit initial | Déploiement rapide « clé en main » |

---

### 5. Méthodologie de Déploiement sur un Parc

1. **Déploiement du socle central** : Installation du serveur **Wazuh** et du serveur **Velociraptor** sur une VM Linux durcie (SELinux *Enforcing*, chiffrement LUKS, pare-feu strict).
2. **Phase d'observation (Mode Audit — 2 à 4 semaines)** : Déploiement des agents Wazuh, de **Sysmon** (Windows) et de **Tetragon/Falco** (Linux), ainsi que activation de **WDAC/AppLocker en mode Audit** afin de cartographier les usages légitimes sans bloquer la production.
3. **Affinage (*Tuning*)** : Création des exceptions dans `local_rules.xml` (Wazuh) et finalisation des listes blanches d'éditeurs signés (WDAC/AppLocker).
4. **Bascule en mode Blocage (*Enforce*) & Active Response** : Activation du blocage préventif et des scripts d'isolation automatique en cas d'alerte critique.
