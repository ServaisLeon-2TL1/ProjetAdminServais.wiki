## Installation du service DNS

### Docker

### Installer l'image

    -> docker pull servaisleon28/projetadmin:DNSExterne

### Check si tout est correct

    -> named-checkzone db.servais /etc/bind/zones/db.servais

### Démarrer l'image

  docker run -d -p 53:53 servaisleon28/projetadmin: 

    -> -d = Run container in background and print container ID
    -> -p = Publish a container's port(s) to the host


## Configuration service DNS

### Modifier les zones

/etc/bind/zones/master/named.conf.local.

### Modifier le fichier de zone

/etc/bind/zones/db.servais

### Modifier des options

/etc/bind/named.conf.options