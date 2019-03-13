## Etat d’avancement
### Schéma Logique


![](https://github.com/thibauth01/AdminSys-Reseaux-Projet/blob/master/Diagram_Logical.png?raw=true)

### Schéma Physique

![](https://github.com/thibauth01/AdminSys-Reseaux-Projet/blob/master/Schéma%20physique.png?raw=true)

### Serveur Web

Les 3 sites de l’entreprise ainsi que la configuration des services web ont été mis en place sur un VPS.
* [intranet.wt2.ephec-ti.be](intranet.wt2.ephec-ti.be)
* [b2b.wt2.ephec-ti.be](b2b.wt2.ephec-ti.be)
* [www.wt2.ephec-ti.be](www.wt2.ephec-ti.be)

MySQL a été installé ce même VPS

Nous arrivons seulement à faire afficher un seul site sur les 3 sur l’adresse IP. Ce site est « b2b.wt2.ephec-ti.be ».

### Serveur DNS

Bind9 a été installé avec docker sous un autre VPS et configuré avec comme Name Server : ns.wt2.ephec-ti.be. Il faut encore installer un serveur DNS interne qui sera accessible seulement par les utilisateurs locaux.
