Service web utilisé : **Apache2**

***

1. Obtenir l'image sur DockerHub

   `docker pull he201573/web:latest`

2. Vérifiez si vous avez bien obtenu l'image

   `docker images`

3. Créer un conteneur docker

   `docker run --name webContainer -p 8080:80 -d he201573/web`

4. Vérifiez que vous avez bien créer le conteneur docker

   `docker ps`

5. Lancer le conteneur

   `docker start webContainer`
