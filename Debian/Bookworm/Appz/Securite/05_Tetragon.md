---------------------------------------------------------------------------------------------------
# <p align='center'> Déploiement de Tetragon sur Serveurs Linux (Systemd) </p>
---------------------------------------------------------------------------------------------------

## 1. Présentation
**Tetragon** est une sonde de sécurité basée sur eBPF permettant d'observer l'activité du noyau Linux en temps réel (processus, fichiers, réseau) et de bloquer activement les comportements malveillants (enforcement). 

Sur nos serveurs Linux, Tetragon tourne en tant que service `systemd` et exporte ses événements au format JSON vers `/var/log/tetragon/tetragon.log`, qui est ensuite collecté par l'agent **Wazuh**.

---

## 2. Prérequis Système
Avant d'installer Tetragon, vérifiez les points suivants sur l'hôte cible :
* **Architecture :** `amd64` (x86_64) ou `arm64`.
* **Noyau Linux :** Version **5.4+** recommandée (5.10+ pour toutes les fonctionnalités de blocage).
* **Support BTF (BPF Type Format) :** Indispensable pour la portabilité des programmes eBPF. Vérifiez sa présence :
  ```bash
  ls -la /sys/kernel/btf/vmlinux
  ```
  *(Si le fichier existe, le noyau est compatible)*.
* **Privilèges :** Accès `root` ou `sudo` pour charger les programmes eBPF dans le noyau.

---

## 3. Installation de Tetragon

### Étape 1 : Téléchargement et installation du binaire
Récupérez la dernière archive officielle depuis GitHub (exemple avec la version `v1.8.0` pour `amd64`) et lancez le script d'installation :

```bash
clear;
# Définir la version cible
TETRAGON_VERSION="v1.8.0"

# Télécharger l'archive
wget -q https://github.com/cilium/tetragon/releases/download/${TETRAGON_VERSION}/tetragon-${TETRAGON_VERSION}-amd64.tar.gz -O /tmp/tetragon-${TETRAGON_VERSION}-amd64.tar.gz;

# Extraire et installer
tar -xvf "/tmp/tetragon-${TETRAGON_VERSION}-amd64.tar.gz" -C "/tmp";
cd "/tmp/tetragon-${TETRAGON_VERSION}-amd64/";
bash ./install.sh;
```

`Tetragon installed successfully!`


### Étape 2 : Vérification du service
L'installeur configure automatiquement le service `systemd`. Vérifiez qu'il est actif :

```bash
clear;
systemctl enable --now tetragon;
systemctl status       tetragon;
```

### Étape 3 : Test de fonctionnement
Par défaut, Tetragon surveille déjà l'exécution des processus. Utilisez la CLI `tetra` pour vérifier le flux en temps réel :

```bash
tetra getevents -o compact
```
*(Ouvrez un second terminal et tapez une commande comme `ls` ou `whoami` pour voir l'événement apparaître instantanément).*

---

## 4. Configuration des Politiques de Sécurité (TracingPolicies)

Les règles de détection et de blocage sont définies dans des fichiers YAML placés dans `/etc/tetragon/tetragon.tp.d/`.

### Exemple : Bloquer la lecture des clés privées SSH par des outils non autorisés
Créez le fichier `/etc/tetragon/tetragon.tp.d/block-ssh-keys.yaml` :

```yaml
apiVersion: cilium.io/v1alpha1
kind: TracingPolicy
metadata:
  name: "protect-ssh-host-keys"
spec:
  kprobes:
  - call: "security_file_open"
    syscall: false
    args:
    - index: 0
      type: "file"
    selectors:
    - matchArgs:
      - index: 0
        operator: "Prefix"
        values:
        - "/etc/ssh/ssh_host_"
      matchBinaries:
      - operator: "NotIn"
        values:
        - "/usr/sbin/sshd"
      matchActions:
      - action: Sigkill
```
*Note : Pour tester une règle sans bloquer la production, retirez le bloc `matchActions` (elle passera en mode observation seule).*

Rechargez Tetragon pour appliquer la nouvelle politique :
```bash
sudo systemctl restart tetragon
```

---

## 5. Intégration avec l'Agent Wazuh

Pour que l'agent Wazuh collecte et remonte les alertes Tetragon au SIEM central :

1. Éditez la configuration de l'agent Wazuh (`/var/ossec/etc/ossec.conf`).
2. Ajoutez le bloc `<localfile>` suivant dans la section `<ossec_config>` :

```xml
<localfile>
  <log_format>json</log_format>
  <location>/var/log/tetragon/tetragon.log</location>
</localfile>
```

3. Redémarrez l'agent Wazuh :
```bash
sudo systemctl restart wazuh-agent
```

---

## 6. Dépannage Rapide

| Symptôme | Cause probable | Solution |
| :--- | :--- | :--- |
| Le service ne démarre pas (`BTF discovery failed`) | Noyau trop ancien ou sans BTF | Vérifier `uname -r` et `/sys/kernel/btf/vmlinux` |
| Aucun événement dans `tetra getevents` | Service arrêté ou socket inaccessible | Vérifier `systemctl status tetragon` et exécuter en `sudo` |
| Processus légitime tué (`SIGKILL`) | Règle `TracingPolicy` trop large | Affiner `matchBinaries` ou retirer `Sigkill` temporairement |
