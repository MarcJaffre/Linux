### 1. Sécurité Réseau, Pare-feu & IDS/IPS

| ID | Application | Description |
| :--- | :--- | :--- |
| XX | Fail2Ban | Outil léger, open source et qui surveille les journaux (SSH, web, mail) et bannit automatiquement via le pare-feu les adresses IP effectuant des tentatives de force brute. |
| 0X | OPNSense | Système d'exploitation open source basé sur FreeBSD faisant office de pare-feu complet, routeur et plateforme réseau (intégrant NAT, VPN, IDS/IPS). |
| XX | Snort | Système historique et gratuit de détection et prévention d'intrusions réseau (IDS/IPS) analysant les paquets en temps réel à l'aide de règles personnalisables. |
| 0X | Suricata | Moteur haute performance de détection et prévention d'intrusion réseau (IDS/IPS) analysant le trafic en temps réel selon des règles et signatures. |
| 0X | Zeek (Bro) | Cadre d'analyse de trafic réseau open source et gratuit qui transforme les flux en journaux détaillés (connexions, DNS, HTTP, certificats SSL) pour la chasse aux menaces (Threat Hunting). |

### 2. SIEM, XDR & Réponse à Incident (DFIR)

| ID | Application | Description |
| :--- | :--- | :--- |
| XX | OSQuery | Permet d'interroger l'état d'un système Debian (processus, ports ouverts, paquets, utilisateurs) comme une base de données SQL pour la détection et l'audit. |
| 06 | Velociraptor | Plateforme avancée de réponse à incident (DFIR) et de visibilité sur les terminaux permettant de collecter des preuves numériques et chasser les menaces à grande échelle. |
| 07 | Wazuh | Plateforme unifiée SIEM et XDR open source assurant la collecte de journaux, la détection d'intrusions sur hôtes (HIDS), l'analyse de vulnérabilités et la réponse active (Xavki). |

### 3. Détection Malware, Antivirus & Rootkits

| ID | Application | Description |
| :--- | :--- | :--- |
| 0X | Chkrootkit | Scanners open source et gratuits conçus pour détecter les rootkits, portes dérobées et modifications suspectes des binaires système sous Debian. |
| XX | ClamAV | Moteur antivirus open source et gratuit permettant de scanner les fichiers, serveurs web et messageries sur Debian à la recherche de malwares et chevaux de Troie. |
| 0X | Rkhunter | Scanners open source et gratuits conçus pour détecter les rootkits, portes dérobées et modifications suspectes des binaires système sous Debian. |
| 09 | YARA | Outil de référence permettant d'identifier et classifier des logiciels malveillants (malwares) en recherchant des signatures textuelles ou binaires dans des fichiers ou la mémoire. |

### 4. Sécurité Système, Noyau & Contrôle d'Exécution

| ID | Application | Description |
| :--- | :--- | :--- |
| 01 | Applocker | Fonctionnalité native Windows permettant de restreindre l'exécution d'applications, scripts et installateurs selon des règles basées sur les chemins, éditeurs ou hachages. |
| XX | Auditd | Système d'audit natif du noyau Linux, enregistrant les appels système, les accès aux fichiers sensibles et les exécutions de commandes sur Debian. |
| 02 | Falco | Outil de détection des menaces en temps réel (runtime security) pour environnements Linux, conteneurs et Kubernetes via l'analyse des appels système. |
| 03 | SeLinux | Module de sécurité intégré au noyau Linux appliquant un contrôle d'accès obligatoire (MAC) pour isoler strictement les processus et fichiers du système. |
| 04 | SYSMON | Service système Windows avancé (Sysinternals) enregistrant en détail l'activité des processus, connexions réseau et modifications de fichiers dans le journal d'événements. |
| 05 | Tetragon | Outil d'observabilité et de sécurité basé sur eBPF permettant de surveiller et bloquer en temps réel des comportements suspects directement au niveau du noyau Linux. |
| 08 | WDAC | Windows Defender Application Control : mécanisme de sécurité Windows moderne (successeur d'AppLocker) verrouillant le système pour n'autoriser que l'exécution de code de confiance. |

### 5. Audit, Vulnérabilités & Threat Intelligence

| ID | Application | Description |
| :--- | :--- | :--- |
| XX | Lynis | Outil d'audit de sécurité et de durcissement (hardening) open source et gratuit qui analyse la configuration d'un système Debian pour détecter les faiblesses et proposer des corrections. |
| 0X | MISP | Plateforme open source et gratuite de renseignement sur les menaces (Threat Intelligence) permettant de collecter, partager et corréler des indicateurs de compromission (IoC). |
| 0X | OpenVAS | Suite complète, open source et gratuite de scan de vulnérabilités permettant d'identifier les failles de sécurité sur l'ensemble des machines d'un réseau depuis un serveur Debian. |
| 0X | Trivy | Scanner de vulnérabilités et de mauvaises configurations open source et gratuit, particulièrement adapté aux conteneurs, dépôts de code et systèmes de fichiers Linux/Debian. |





Guide Wazuh: [Xavki](https://xavki.blog/tutoriels-wazuh/)
