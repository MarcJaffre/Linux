--------------------------------------------------------------------------------------------------------------------------
# <p align='center'> Déploiement de YARA sur Serveurs Linux </p>
--------------------------------------------------------------------------------------------------------------------------
## I. Base
### A. Installation du paquet
```bash
clear;
apt install -y yara;
```

### B. Vérification
```bash
clear;
yara --version;
```

### C. Préparation de l'arborescence et des règles
Pour disposer immédiatement de milliers de détections (webshells, reverse shells, malwares Linux), vous pouvez récupérer les règles maintenues par **Florian Roth (Signature-Base)** :

```bash
clear;
apt install -y git;
mkdir -p  /var/ossec/ruleset/yara/rules;
chmod 750 /var/ossec/ruleset/yara/rules;

git clone --depth 1  https://github.com/Neo23x0/signature-base.git /tmp/signature-base;
cp /tmp/signature-base/yara/*.yar /var/ossec/ruleset/yara/rules;
```

*(Note : Certains fichiers communautaires contiennent des variables spécifiques à l'outil LOKI comme 

### D. Création d'un fichier de test (Règle EICAR / Webshell simple)
Créez le fichier `/var/ossec/ruleset/yara/rules/linux_custom.yar` pour valider le bon fonctionnement :

```bash
clear;
cat > /var/ossec/ruleset/yara/rules/linux_custom.yar << 'EOF'
rule Detect_PHP_Webshell_Generic {
    meta:
        description = "Detecte un webshell PHP basique utilisant system() ou exec()"
        author = "SOC Lab"
        severity = "high"
    strings:
        $php = "<?php" nocase
        $s1 = "system($_" nocase
        $s2 = "exec($_" nocase
        $s3 = "shell_exec($_" nocase
        $s4 = "passthru($_" nocase
    condition:
        $php and (1 of ($s*))
}
EOF
```

### E. Test de validation local
#### 1. Créez un fichier malveillant factice dans `/tmp` :
```bash
echo '<?php system($_GET["cmd"]); ?>' > /tmp/test_shell.php
```

#### 2. Lancez un scan YARA manuel sur `/tmp` 
```bash
yara -r /var/ossec/ruleset/yara/rules/linux_custom.yar /tmp/
```

*Résultat attendu :*
```text
Detect_PHP_Webshell_Generic /tmp/test_shell.php
```

#### 3. Nettoyez le fichier de test :
```bash
rm -f /tmp/test_shell.php
```

