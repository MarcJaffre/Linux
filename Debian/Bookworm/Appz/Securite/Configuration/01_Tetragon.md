--------------------------------------------------------------------------------------------------------------
# <p align='center'> Configuration du module Tetragon </p>
--------------------------------------------------------------------------------------------------------------

## I. Base : Comprendre la logique en 30 secondes

Imaginez Tetragon comme un **vigile placé directement dans le cerveau de Linux (le noyau)**.

Tout programme qui veut agir sur le serveur (ouvrir un fichier, lancer une commande, accéder au réseau) doit obligatoirement demander la permission au noyau. Tetragon écoute ces demandes en direct.

La logique d'une règle tient en une seule phrase :
> **"Si [TEL PROGRAMME] essaie de faire [TELLE ACTION], alors [JE NOTE L'ALERTE] ou [JE LE TUE TOUT DE SUITE]."**

---

### A. L'anatomie d'une règle : La `TracingPolicy`

Tetragon ne devine pas ce qu'il doit surveiller : on lui donne des consignes via de petits fichiers YAML appelés **`TracingPolicies`** (rangés dans `/etc/tetragon/tetragon.tp.d/`).

Chaque règle fonctionne comme un entonnoir en **4 étapes simples** :

```mermaid
flowchart TD
    A["<b>1. Le Capteur (Hook)</b><br/><i>Quoi surveiller ?</i><br/>(ex: ouverture d'un fichier, lancement d'une commande)"] --> B["<b>2. La Cible (Args)</b><br/><i>Quelle info récupérer ?</i><br/>(ex: le nom du fichier ou de la commande)"]
    B --> C["<b>3. La Condition (Selectors)</b><br/><i>Est-ce interdit ?</i><br/>(ex: le fichier est /etc/shadow ET ce n'est pas le programme officiel)"]
    C --> D["<b>4. La Sanction (MatchActions)</b><br/><i>Que faire ?</i><br/>(Juste noter dans les logs OU tuer le programme immédiatement)"]

    style A fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#f8fafc
    style B fill:#1e293b,stroke:#818cf8,stroke-width:2px,color:#f8fafc
    style C fill:#1e293b,stroke:#f59e0b,stroke-width:2px,color:#f8fafc
    style D fill:#1e293b,stroke:#ef4444,stroke-width:2px,color:#f8fafc
```

#### 1. Le Capteur (`kprobes`) — *Quoi surveiller ?*
On choisit l'événement système à écouter : (/sys/kernel/debug/tracing/available_filter_functions)

* `sys_execve` : Dès qu'un programme est lancé.
* `security_file_open` : Dès qu'un fichier est ouvert.
* `tcp_connect` : Dès qu'une connexion réseau sort vers Internet.

#### 2. La Cible (`args`) — *Quelle information lire ?*
On dit à Tetragon quelle donnée récupérer dans l'événement : (/sys/kernel/debug/tracing/available_events)
* *Exemple :* Récupérer le chemin du fichier ouvert (`type: "file"`) ou le nom de la commande lancée (`type: "string"`) à l'index `0`.

#### 3. La Condition (`selectors`) — *Est-ce suspect ?*
C'est ici que l'on filtre pour éviter les fausses alertes en combinant deux vérifications (`matchArgs` et `matchBinaries`) :
* **Liste Blanche (`NotIn`) :** *"Si quelqu'un ouvre `/etc/shadow` et que ce n'est **pas** le programme officiel `/usr/bin/passwd`..."*
* **Liste Noire (`In`) :** *"Si le serveur web (`nginx`) essaie de lancer un terminal (`bash`)..."*

#### 4. La Sanction (`matchActions`) — *Que faire si c'est suspect ?*
* **Mode Observation (sans `matchActions`) :** Tetragon laisse faire, mais écrit une ligne d'alerte JSON dans `/var/log/tetragon/tetragon.log` (pour prévenir Wazuh).
* **Mode Blocage (`action: Sigkill`) :** Tetragon tue instantanément le programme fautif avant même que l'action ne réussisse, et écrit l'alerte dans le log.

<br />

### B. Ce que Tetragon fait "par défaut" (Sans aucune règle)

Même si le dossier `tetragon.tp.d/` est vide, Tetragon travaille déjà en arrière-plan :
* Il enregistre automatiquement **chaque programme qui démarre** (`process_exec`) et **qui s'arrête** (`process_exit`).
* Pour chaque événement, il note la carte d'identité complète : **qui** a lancé la commande (utilisateur), **quel programme** l'a lancée (processus parent) et **avec quels paramètres**.

---

### C. Exemple concret décortiqué

**Objectif :** Empêcher un pirate qui a compromis notre site web (`nginx` ou `php-fpm`) d'ouvrir un terminal de commande (`bash`, `sh`) pour prendre le contrôle du serveur.

```yaml
apiVersion: cilium.io/v1alpha1
kind: TracingPolicy
metadata:
  name: "anti-webshell-block"
spec:
  kprobes:
  - call: "sys_execve"               # 1. CAPTEUR : Écouter chaque lancement de programme
    syscall: true
    args:
    - index: 0                       # 2. CIBLE : Lire le nom du programme qui va démarrer
      type: "string"
    selectors:
    - matchBinaries:                 # 3. CONDITION A : Si le demandeur est le serveur web...
      - operator: "In"
        values:
        - "/usr/sbin/nginx"
        - "/usr/sbin/php-fpm8.2"
        followChildren: true
      matchArgs:                     # 3. CONDITION B : ...ET qu'il essaie d'ouvrir un terminal
      - index: 0
        operator: "In"
        values:
        - "/bin/sh"
        - "/bin/bash"
        - "/usr/bin/dash"
      matchActions:                  # 4. SANCTION : Tuer le programme sur-le-champ !
      - action: Sigkill
```
