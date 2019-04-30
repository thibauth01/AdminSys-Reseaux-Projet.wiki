## Cahier des charges
Durant ce projet, nous devons proposer une architecture qui permet la mise en place de trois services web (un site statique en HTML/CSS pour le site vitrine, et de sites dynamiques en PHP/MySQL pour l’ERP et le site de vente en ligne) qui utilisent comme adresse le domaine de base : wt2.ephec-ti.be, afin de pouvoir mettre le site “www.woodytoys.be” en ligne.

Le site web nous est fourni, nous ne devons donc pas le programmer mais il faut cependant mettre en place des solutions pour pouvoir l’héberger.

Pour la partie intranet, il nous est également demandé que le PC employé doit avoir accès à l’internet et à l’intranet. Cependant, nous devons encore améliorer le serveur pour qu’un employé en voyage puisse avoir accès à l’intranet avec un login et un mot de passe.

## Cahier des charges détaillé
Plus concrètement, nous devons mettre en place une architecture web qui prend en place les trois sites suivants :
- Un site global : www.wt2.ephec-ti.be qui doit être disponible et joignable depuis internet. 
- Un site B2B : b2b.wt2.ephec-ti.be qui doit également être joignable depuis internet.
Le serveur responsable du site B2B doit pouvoir contacter le service de base de données
qui permettra de gérer les commandes en ligne.
- Un site intranet : intranet.wt2.ephec-ti.be qui doit être accessible depuis un poste employé
et non depuis l’internet. Nous pouvons éventuellement faire une connexion à distance avec un login et un mot de passe, pour permettre aux employés en voyage à l’étranger de pourvoir également se connexion sur les serveur intranet.
-
Nous devons aussi mettre en place une infrastructure mail fournissant :
- Une adresse mail à chaque employé (client mail classique)
- Une adresse pour la secrétaire : contact@wt2.ephec-ti.be
- Une adresse pour les commerciaux : b2b@wt2.ephec-ti.be