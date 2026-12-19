## 0. Glossaire des termes de cybersécurité

| Terme / Acronyme        | Signification complète                      | Définition simple                                                                                                                                                 |
| :---------------------- | :------------------------------------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **DFIR**                | *Digital Forensics and Incident Response*   | Discipline regroupant l'investigation numérique (recherche de preuves après une attaque) et la réponse à incident (contenir et nettoyer l'attaque).               |
| **eBPF**                | *Extended Berkeley Packet Filter*           | Technologie moderne du noyau Linux permettant d'exécuter des programmes de surveillance et de sécurité très rapides sans modifier le noyau lui-même.              |
| **EDR**                 | *Endpoint Detection and Response*           | Solution installée sur les postes et serveurs qui surveille en continu les comportements suspects pour détecter et bloquer les menaces avancées.                |
| **FIM**                 | *File Integrity Monitoring*                 | Surveillance de l'intégrité des fichiers : mécanisme alertant en temps réel dès qu'un fichier ou dossier critique est créé, modifié ou supprimé.                |
| **Hardening**           | Durcissement système                        | Ensemble des actions visant à réduire la surface d'attaque d'un système (suppression des services inutiles, restriction des droits, configuration sécurisée).     |
| **HIDS**                | *Host-based Intrusion Detection System*     | Système de détection d'intrusion installé directement sur une machine (poste ou serveur) pour surveiller ses fichiers, processus et journaux internes.            |
| **IDS**                 | *Intrusion Detection System*                | Système qui analyse le trafic réseau en temps réel pour détecter une attaque et envoyer une alerte, sans bloquer le flux.                                         |
| **IoC**                 | *Indicator of Compromise*                   | Preuve technique laissée par une attaque (adresse IP malveillante, nom de domaine, signature d'un fichier virus, clé de registre modifiée).                       |
| **IPS**                 | *Intrusion Prevention System*               | Système placé sur le chemin du trafic réseau qui détecte et bloque activement les paquets malveillants en temps réel.                                             |
| **MAC**                 | *Mandatory Access Control*                  | Contrôle d'accès obligatoire : politique de sécurité stricte où le système (et non l'utilisateur) décide quels processus ont le droit d'accéder à quels fichiers. |
| **NAT**                 | *Network Address Translation*               | Mécanisme permettant de traduire des adresses IP privées (réseau local) vers une adresse IP publique (Internet).                                                  |
| **NGFW**                | *Next-Generation Firewall*                  | Pare-feu nouvelle génération capable d'inspecter le contenu applicatif du trafic (au-delà des simples ports IP) pour bloquer les menaces modernes.                |
| **Rootkit**             | Outil de dissimulation                      | Logiciel malveillant conçu pour cacher la présence d'un pirate ou d'un virus sur un système en prenant le contrôle au niveau le plus profond (noyau).             |
| **Runtime Security**    | Sécurité à l'exécution                      | Surveillance en temps réel du comportement d'une application ou d'un conteneur pendant qu'il fonctionne, afin de bloquer toute action anormale.                   |
| **SIEM**                | *Security Information and Event Management* | Plateforme centrale qui collecte, stocke et corrèle les journaux (*logs*) de tous les équipements pour détecter les attaques et générer des alertes.              |
| **SOAR**                | *Security Orchestration, Automation & Response* | Ensemble d'outils permettant d'automatiser les actions de défense (ex. : blocage d'IP ou isolation d'un poste) dès qu'une alerte est détectée.              |
| **Threat Hunting**      | Chasse aux menaces                          | Recherche proactive et manuelle de pirates ou de menaces cachées dans le réseau ou les journaux, avant même qu'une alerte automatique ne se déclenche.            |
| **Threat Intelligence** | Renseignement sur les menaces               | Collecte et analyse d'informations sur les méthodes, outils et infrastructures des cybercriminels afin d'anticiper et bloquer leurs attaques.                     |
| **VPN**                 | *Virtual Private Network*                   | Réseau privé virtuel créant un tunnel chiffré et sécurisé entre deux appareils ou réseaux à travers Internet.                                                     |
| **XDR**                 | *Extended Detection and Response*           | Évolution du SIEM/EDR qui croise les données des postes, du réseau et des serveurs pour détecter des attaques complexes et automatiser la réponse.                |



### 1. Sécurité Réseau, Pare-feu & IDS/IPS

| ID   | Application | Description                                                                                                                                                                                 |
| :--- | :---------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 0X   | CrowdSec    | Moteur de sécurité collaboratif et open source (IPS comportemental) qui analyse les journaux pour bloquer les attaques en temps réel et partage les IP malveillantes avec sa communauté. |
| XX   | Fail2Ban    | Outil léger, open source et qui surveille les journaux (SSH, web, mail) et bannit automatiquement via le pare-feu les adresses IP effectuant des tentatives de force brute.                 |
| 0X   | OPNSense    | Système d'exploitation open source basé sur FreeBSD faisant office de pare-feu complet, routeur et plateforme réseau (intégrant NAT, VPN, IDS/IPS).                                         |
| XX   | Snort       | Système historique et gratuit de détection et prévention d'intrusions réseau (IDS/IPS) analysant les paquets en temps réel à l'aide de règles personnalisables.                             |
| 0X   | Suricata    | Moteur haute performance de détection et prévention d'intrusion réseau (IDS/IPS) analysant le trafic en temps réel selon des règles et signatures.                                          |
| 0X   | Zeek (Bro)  | Cadre d'analyse de trafic réseau open source et gratuit qui transforme les flux en journaux détaillés (connexions, DNS, HTTP, certificats SSL) pour la chasse aux menaces (Threat Hunting). |
| 0X   | Zenarmor    | Pare-feu applicatif nouvelle génération (NGFW) s'intégrant à OPNsense pour filtrer le trafic web, bloquer le phishing et inspecter les flux chiffrés.                                        |

### 2. SIEM, XDR & Réponse à Incident (DFIR)

| ID   | Application  | Description                                                                                                                                                                        |
| :--- | :----------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| XX   | OSQuery      | Permet d'interroger l'état d'un système Debian (processus, ports ouverts, paquets, utilisateurs) comme une base de données SQL pour la détection et l'audit.                       |
| 06   | Velociraptor | Plateforme avancée de réponse à incident (DFIR) et de visibilité sur les terminaux permettant de collecter des preuves numériques et chasser les menaces à grande échelle.         |
| 07   | Wazuh        | Plateforme unifiée SIEM et XDR open source assurant la collecte de journaux, la détection d'intrusions sur hôtes (HIDS), l'analyse de vulnérabilités et la réponse active (Xavki). |

### 3. Détection Malware, Antivirus & Rootkits

| ID   | Application | Description                                                                                                                                                                          |
| :--- | :---------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0X   | Chkrootkit  | Scanners open source et gratuits conçus pour détecter les rootkits, portes dérobées et modifications suspectes des binaires système sous Debian.                                     |
| XX   | ClamAV      | Moteur antivirus open source et gratuit permettant de scanner les fichiers, serveurs web et messageries sur Debian à la recherche de malwares et chevaux de Troie.                   |
| 0X   | Rkhunter    | Scanners open source et gratuits conçus pour détecter les rootkits, portes dérobées et modifications suspectes des binaires système sous Debian.                                     |
| 09   | YARA        | Outil de référence permettant d'identifier et classifier des logiciels malveillants (malwares) en recherchant des signatures textuelles ou binaires dans des fichiers ou la mémoire. |

### 4. Sécurité Système, Noyau & Contrôle d'Exécution

| ID   | Application | Description                                                                                                                                                                          |
| :--- | :---------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0X   | AppArmor    | Module de sécurité du noyau Linux (activé par défaut sur Debian) appliquant un contrôle d'accès obligatoire (MAC) via des profils par application.                                      |
| 01   | Applocker   | Fonctionnalité native Windows permettant de restreindre l'exécution d'applications, scripts et installateurs selon des règles basées sur les chemins, éditeurs ou hachages.          |
| XX   | Auditd      | Système d'audit natif du noyau Linux, enregistrant les appels système, les accès aux fichiers sensibles et les exécutions de commandes sur Debian.                                   |
| 02   | Falco       | Outil de détection des menaces en temps réel (runtime security) pour environnements Linux, conteneurs et Kubernetes via l'analyse des appels système.                                |
| 03   | SeLinux     | Module de sécurité intégré au noyau Linux appliquant un contrôle d'accès obligatoire (MAC) pour isoler strictement les processus et fichiers du système.                             |
| 04   | SYSMON      | Service système Windows avancé (Sysinternals) enregistrant en détail l'activité des processus, connexions réseau et modifications de fichiers dans le journal d'événements.          |
| 05   | Tetragon    | Outil d'observabilité et de sécurité basé sur eBPF permettant de surveiller et bloquer en temps réel des comportements suspects directement au niveau du noyau Linux.                |
| 08   | WDAC        | Windows Defender Application Control : mécanisme de sécurité Windows moderne (successeur d'AppLocker) verrouillant le système pour n'autoriser que l'exécution de code de confiance. |

### 5. Audit, Vulnérabilités & Threat Intelligence

| ID   | Application | Description                                                                                                                                                                                |
| :--- | :---------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| XX   | Lynis       | Outil d'audit de sécurité et de durcissement (hardening) open source et gratuit qui analyse la configuration d'un système Debian pour détecter les faiblesses et proposer des corrections. |
| 0X   | MISP        | Plateforme open source et gratuite de renseignement sur les menaces (Threat Intelligence) permettant de collecter, partager et corréler des indicateurs de compromission (IoC).            |
| 0X   | OpenVAS     | Suite complète, open source et gratuite de scan de vulnérabilités permettant d'identifier les failles de sécurité sur l'ensemble des machines d'un réseau depuis un serveur Debian.        |
| 0X   | Trivy       | Scanner de vulnérabilités et de mauvaises configurations open source et gratuit, particulièrement adapté aux conteneurs, dépôts de code et systèmes de fichiers Linux/Debian.              |


Guide Wazuh: [Xavki](https://xavki.blog/tutoriels-wazuh/)
