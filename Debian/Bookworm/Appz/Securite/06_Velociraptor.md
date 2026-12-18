--------------------------------------------------------------------------------------------------------------------------
# <p align='center'> Guide de déploiement de Velociraptor </p>
--------------------------------------------------------------------------------------------------------------------------
## I. Installation
### A. Téléchargement
```bash
clear;
RELEASE="v0.77.4"
wget -q https://github.com/Velocidex/velociraptor/releases/download/${RELEASE}/velociraptor-${RELEASE}-linux-amd64-sumo-musl.gz -O /tmp/velociraptor-${RELEASE}-linux-amd64-sumo-musl.gz;
gunzip -c "/tmp/velociraptor-${RELEASE}-linux-amd64-sumo-musl.gz" > "/tmp/velociraptor";
chmod +x "/tmp/velociraptor";
```

### B. Génération de la configuration
Le FQDN de la machine est `sl-appz-01.lab.local`. (Le FQDN est fonctionnnel)
```bash
clear;
/tmp/velociraptor config generate -i
```

### C. Modification de la configuration
```bash
clear;
sed -i -e "s|bind_address: .*|bind_address: 0.0.0.0|g" /root/server.config.yaml;
```

### D. Génération du paquet Debian
```bash
clear;
/tmp/velociraptor --config server.config.yaml debian server;
/tmp/velociraptor --config server.config.yaml config client > client.config.yaml;
```

### E. Installation du paquet
```bash
dpkg -i velociraptor-server-0.77.4.amd64.deb
```

### F. Accéder à l'url
```bash
https://sl-appz-01.lab.local:8889 (marc : admin)
```
