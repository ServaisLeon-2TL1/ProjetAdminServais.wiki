## Installation du service VoIP

### Docker

### Installer l'image

    -> docker pull servaisleon28/projetadmin:VoIP


### Démarrer l'image

    -> docker run -d -p 5060:5060 servaisleon28/projetadmin:VoIP

***


    -> -d = Run container in background and print container ID

***

    -> -p = Publish a container's port(s) to the host

***

    -> Why port 5060? UDP Port 5060 is for SIP communication


## Configuration service VoIP

    -> sip.conf: Riche en fonctionnalités de tous les modules de canal d'Asterisk.

***

    -> iax.conf: Relient les systèmes Asterisk entre eux à travers différents réseaux physiques.

***

    -> extensions.conf: Contient le "plan de numérotation" d'Asterisk.

***

    -> queues.conf: Ce fichier de configuration est utilisé pour créer des files d'attente.

***

    -> users.conf: Pour définir les utilisateurs.

***

    -> voicemail.conf: Pour définir des voicemails.

