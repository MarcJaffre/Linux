# Chronologie de Configuration — Stack Sécurité Full Linux

Ce document présente l'ordre chronologique recommandé pour configurer et interconnecter les briques de notre architecture de défense Linux (**Tetragon**, **Wazuh 5.0**, **YARA** et **Velociraptor**).

---

## Vue d'ensemble du flux

```text
[Noyau Linux] ──(eBPF)──> [Tetragon] ──(Logs JSON)──> [Wazuh Agent] ──> [Wazuh Server]
                                                            │                  │
                                                       (FIM / Scan)      (Investigation)
                                                            ▼                  ▼
                                                         [YARA]         [Velociraptor]
```

---

## Étape 1 : Tetragon (Prévention & Télémétrie Noyau)
**Objectif :** Définir ce que le noyau doit observer et bloquer en temps réel avant d'envoyer les données au SIEM.
* Déploiement des `TracingPolicies` dans `/etc/tetragon/tetragon.tp.d/`.
* Activation du blocage actif (`Sigkill`) sur l'accès aux fichiers critiques (`/etc/shadow`, clés SSH) et sur l'exécution de shells depuis des services exposés (anti-webshell).
* Validation de la génération des événements JSON dans `/var/log/tetragon/tetragon.log`.

## Étape 2 : Wazuh 5.0 (Collecte & Corrélation SIEM)
**Objectif :** Centraliser les événements système et traduire les logs bruts de Tetragon en alertes exploitables.
* **Côté Agent :** Configuration du bloc `<localfile>` (`json`) pour lire le flux de Tetragon en temps réel.
* **Côté Serveur :** Création des règles personnalisées dans `/var/ossec/etc/rules/local_rules.xml` pour catégoriser les détections et les blocages (`SIGKILL`) remontés par Tetragon.
* Vérification des alertes sur le Dashboard Wazuh (*Threat Hunting*).

## Étape 3 : YARA + Wazuh (Détection de Malwares & Réponse Active)
**Objectif :** Automatiser l'analyse statique des fichiers suspects créés sur le serveur.
* Activation du module **FIM** (*File Integrity Monitoring*) de Wazuh en mode temps réel (`realtime="yes"`) sur les répertoires sensibles (`/tmp`, `/var/www`).
* Configuration d'un script d'**Active Response** Wazuh pour déclencher automatiquement le moteur `yara` dès qu'un fichier est ajouté ou modifié.
* Remontée d'une alerte critique dans Wazuh en cas de correspondance avec une signature `.yar`.

## Étape 4 : Velociraptor (Chasse aux Menaces & Investigation DFIR)
**Objectif :** Préparer la levée de doute et la réponse à incident à distance.
* Vérification de l'enrôlement des agents Linux dans la console web Velociraptor.
* Importation des règles YARA personnalisées dans l'interface pour permettre le scan à la demande des processus en mémoire (RAM) ou du disque lors d'une alerte Wazuh.
