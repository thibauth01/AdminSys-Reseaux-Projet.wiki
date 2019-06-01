Service Mail utilisé: postfix + dovecot


1. Récupérer l'image docker

   `docker pull he201573/mail:latest`

2. récupérer le docker-compose:

   `curl -o docker-compose.yml 'https://raw.githubusercontent.com/thibauth01/AdminSys-Reseaux-Projet/master/mail/docker-compose.yml?token=AI7UJ7M5VACAQC4H6EAV3KC47OWM6'`

3. Lancer le serveur Mail:

   `docker-compose up -d`