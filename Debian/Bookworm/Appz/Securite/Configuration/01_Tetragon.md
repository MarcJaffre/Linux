--------------------------------------------------------------------------------------------------------------
# <p align='center'> Configuration du module Tetraton </p>
--------------------------------------------------------------------------------------------------------------
## I. Base
### A. L'anatomie d'une règle : La TracingPolicy
Tetragon ne devine pas ce qu'il doit surveiller : on lui donne des instructions via des fichiers YAML appelés `TracingPolicies` (placés dans `/etc/tetragon/tetragon.tp.d/`).

Une `TracingPolicy` repose sur une logique en 4 étapes séquentielles, exactement comme un entonnoir :
```mermaid
flowchart TD
    A["<b>1. Point d'accroche (Hook)</b><br/><i>Où regarder dans le noyau ?</i><br/>(ex: sys_execve, security_file_open)"] --> B["<b>2. Arguments (Args)</b><br/><i>Quelles données récupérer ?</i><br/>(ex: index 0 = chemin du fichier)"]
    B --> C["<b>3. Filtres (Selectors)</b><br/><i>Est-ce suspect ?</i><br/>(ex: fichier == /etc/shadow ET binaire != passwd)"]
    C --> D["<b>4. Actions (MatchActions)</b><br/><i>Que faire si c'est vrai ?</i><br/>(Observation JSON ou Blocage Sigkill)"]

    style A fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#f8fafc
    style B fill:#1e293b,stroke:#818cf8,stroke-width:2px,color:#f8fafc
    style C fill:#1e293b,stroke:#f59e0b,stroke-width:2px,color:#f8fafc
    style D fill:#1e293b,stroke:#ef4444,stroke-width:2px,color:#f8fafc
```

#### 1 : Le Hook (`kprobes`, `tracepoints`, `uprobes`)
C'est le capteur. On indique à Tetragon à quelle fonction interne du noyau il doit s'accrocher :

• `sys_execve` : Dès qu'un programme est exécuté.

• `security_file_open` : Dès qu'un fichier est ouvert.

• `tcp_connect` : Dès qu'une connexion réseau sortante est initiée.


#### 2 : Les Arguments (args)
Une fonction du noyau manipule des paramètres (des index `0`, `1`, `2`...). On dit à Tetragon quels paramètres extraire et comment les lire (ex: lire l'argument `0` comme un chemin de fichier `file`, ou l'argument `1` comme une chaîne de caractères `string`).

#### 3 : Les Sélecteurs (`selectors`) — Le cœur de la logique
Par défaut, des milliers d'événements se produisent chaque seconde. Les sélecteurs servent à filtrer le bruit pour ne garder que ce qui nous intéresse, en combinant des conditions (`matchBinaries`, `matchArgs`, `matchNamespaces`, etc.) :

• Exemple logique : "Si le fichier ouvert commence par `/etc/shadow` (matchArgs) ET que le binaire qui demande l'ouverture n'est pas `/usr/bin/passwd` (`matchBinaries` avec l'opérateur `NotIn`)..."

#### 4 : Les Actions (`matchActions`)
Si toutes les conditions d'un sélecteur sont réunies :
• Sans `matchActions` (Mode Observation)   : Tetragon génère simplement un log JSON dans `/var/log/tetragon/tetragon.log` (idéal pour Wazuh).

• Avec `action: Sigkill` (Mode Prévention) : Le noyau tue immédiatement le processus coupable et génère un log JSON indiquant que l'action a été bloquée.

<br />

#### B. Ce que Tetragon fait "par défaut" (Sans aucune règle)

Même sans fichier YAML dans `tetragon.tp.d/`, Tetragon possède un comportement de base intégré :

• Il trace automatiquement le cycle de vie de tous les processus (`process_exec` au démarrage d'un programme, et `process_exit` à sa fermeture).

• Il enrichit chaque événement avec le contexte complet : PID, PPID (processus parent), utilisateur (UID), binaire exécuté, arguments de la commande, et même le nom du conteneur/Pod si Kubernetes est utilisé.

#### D. Exemple concret décortiqué pour votre doc
Voici comment traduire une règle métier en `TracingPolicy` pour illustrer votre documentation :

• Objectif : Empêcher un serveur web (nginx ou php-fpm) de lancer un interpréteur de commandes (`bash`, `sh`), signe classique d'une attaque par Webshell.
```yaml
apiVersion: cilium.io/v1alpha1
kind: TracingPolicy
metadata:
  name: "anti-webshell-block"
spec:
  kprobes:
  - call: "sys_execve"               # 1. HOOK : Surveiller toute exécution de programme
    syscall: true
    args:
    - index: 0                       # 2. ARG : Récupérer le nom du binaire exécuté
      type: "string"
    selectors:
    - matchBinaries:                 # 3. FILTRE A : Si le processus PARENT est le serveur web
      - operator: "In"
        values:
        - "/usr/sbin/nginx"
        - "/usr/sbin/php-fpm8.2"
        followChildren: true
      matchArgs:                     # 3. FILTRE B : ET qu'il essaie de lancer un shell
      - index: 0
        operator: "In"
        values:
        - "/bin/sh"
        - "/bin/bash"
        - "/usr/bin/dash"
      matchActions:                  # 4. ACTION : Tuer le processus immédiatement
      - action: Sigkill
```
