## Installation du service WEB

### Docker

### Installer l'image

    -> docker pull servaisleon28/projetadmin:WEB


### Démarrer l'image

  docker run -d -p 80:80 servaisleon28/projetadmin:WEB

    -> -d = Run container in background and print container ID
    -> -p = Publish a container's port(s) to the host


## Configuration service DNS

### Entrer dans le container

    -> docker exec -it ContainerID bash

### Pour modifier le WWW -> accesible en externe sous "www.servais.ephec-ti.be"

  1. Dans le dossier "templates" vous pouvez modifier le index.html
  2. Dans le dossier "static" vous trouverez le css


### Pour modifier le B2B -> accesible en externe sous "b2b.servais.ephec-ti.be"
### Pour modifier le INTRANET  -> accesible en interne sous "intranet.servais.ephec-ti.be"
