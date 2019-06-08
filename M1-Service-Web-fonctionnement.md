# Fonctionnement logique
## Serveur Web 
Nous avons d’abord testé toutes les configurations dans un container Docker et, lorsqu’elles étaient correctes, nous nous sommes attelés à la création du Dockerfile.

Les 3 sites de l’entreprise ainsi que la configuration des services web ont été mis en place sur un VPS.

* [Woodytoys](http://www.wt2.ephec-ti.be)

* [b2b](http://b2b.wt2.ephec-ti.be) 

* [Intranet](http://intranet.wt2.ephec-ti.be)

Le site b2b a été créé à l’aide de php pour rendre un dynamisme au site et pouvoir manipuler la base de données.

L’installation de PHP sur le serveur n’a pas posé de réels problèmes, hormis l’implémentation dans le Dockerfile. 
### Services Proposés: Apache & Nginx 
### Programme utilisé : Apache
Apache est le serveur le plus répandu sur Internet. Il s'agit d'une application fonctionnant à la base sur les systèmes d'exploitation de type Unix, mais il a désormais été porté sur de nombreux systèmes, dont Microsoft Windows.
## Serveur DNS
Bind9 a été installé avec docker sous un autre VPS et configuré avec comme Name Server : ns.wt2.ephec-ti.be. 

Le serveur DNS fonctionne pour les requêtes internes et externes grâce à des views.

Seul le réseau interne a accès à intranet.wt2.ephec-ti.be.
### Programme utilisé : Bind9
BIND9 est le serveur DNS le plus utilisé sur Internet, spécialement sur les systèmes de type UNIX et est devenu  un standard.

## Serveur Base de données
Une base de donnée a été créée pour le site intranet.wt2.ephec-ti.be.

L’installation de mysql ne nous a posé aucun soucis lors de l’installation dans un container. Néanmoins.
