Service web utilisé : **Apache2**

***

1. Obtenir l'image sur DockerHub

   `docker push he201573/web:latest`

2. Créer un conteneur docker

   `docker run -p 8080:80 -d web`