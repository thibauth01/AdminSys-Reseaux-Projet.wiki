## Difficultés
Nous n’avons pas eu facile au début n’ayant aucune base en DockerFile ou autre … Nous avons d’abord dû commencer par examiner et lire plusieurs documentations trouvées sur internet ou données par les professeurs. Après plusieurs heures à être passés sur ses documents, nous nous sommes lancés dans le vif du sujet ! Brian a voulu prendre le serveur DNS en main et Thibaut le serveur Web, Gauthier étant absent durant un certain temps au début du projet, il prendra le serveur Mail en main.

Pour commencer plus précisément, Brian  a eu du mal concernant le serveur DNS pour configurer les views sachant qu’un seul réseau interne peut accéder à la zone interne.
Mais après mainte recherche denouveau sur internet, nous avons trouvé et surtout, compris comment fonctionnait le DNS.

Ensuite, Pour le serveur Web, nous avons fait maintes recherches sans vraiment trouver de solution directement ou explicitement… Par faute de temps et de difficulté, nous n’avons pas su rendre les 3 sites internet dans les dates demandées mais un seul site… Problèmes ? Nous n’avions pas utilisé Docker correctement… Après encore plusieurs recherches pour encore mieux comprendre Docker, nous avons tout repris depuis le début et recommencer à tout configurer correctement avec Docker.

## Nos choix 
Pour commencer, parlons du serveur DNS, nous avons directement tourné notre choix vers Bind car nous avons utilisé un tutoriel de déploiement d’un serveur DNS utilisant Bind.

Enfin, pour le serveur Web, nous avions essayé d’utiliser Apache et Nginx… Après quelques essayes, nous avons décidé d’utiliser Apache car nous avions plus de facilité et que celui-ci est plus connu.
