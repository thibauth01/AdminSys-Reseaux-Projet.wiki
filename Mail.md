# Télécharger l'image docker
## récupère l'image docker
`docker pull tvial/docker-mailserver:latest`
## récupérer les outils
* `curl -o setup.sh https://raw.githubusercontent.com/tomav/docker-mailserver/master/setup.sh; chmod a+x ./setup.sh`
* `curl -o docker-compose.yml https://raw.githubusercontent.com/tomav/docker-mailserver/master/docker-compose.yml.dist`
* `curl -o .env https://raw.githubusercontent.com/tomav/docker-mailserver/master/.env.dist`

## Configurer l'image
Dans le fichier .env il faut changer la ligne DOMAINNAME par DOMAINNAME=wt2.ephec-ti.be

## Créer de nouveaux utilisateur
On créé deux nouveaux utilisateur:
* `./setup.sh email add b2b@wt2.ephec-ti.be`
* `./setup.sh email add contact@wt2.ephec-ti.be`
## Démarrer le container
`docker-compose up -d mail`