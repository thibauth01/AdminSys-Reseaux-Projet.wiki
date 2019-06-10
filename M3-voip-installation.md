Service voip utilisé: Asterisk


1. Récupérer l'image docker

   `docker pull he201573/voip:latest`

2. récupérer le docker-compose:

   `curl -o docker-compose.yml 'https://raw.githubusercontent.com/thibauth01/AdminSys-Reseaux-Projet/master/voip/docker-compose.yml?token=AI7UJ7NR2IONIKGW54TMY2C5AYBII'`

   [Lien](https://raw.githubusercontent.com/thibauth01/AdminSys-Reseaux-Projet/master/voip/docker-compose.yml?token=AI7UJ7KUIEVGEEMTCOIAKW246Y7Y6')

3. Lancer le serveur VOIP:

   `docker-compose up -d`

# Utilisation

Pour pouvoir utiliser vos numéros de services, on vous conseil de télécharger cette app:

[Zoiper 5](https://www.zoiper.com/en/voip-softphone/download/current)

Domain: `sip.wt2.ephec-ti.be`

Username: `num`

Password:`pwd`