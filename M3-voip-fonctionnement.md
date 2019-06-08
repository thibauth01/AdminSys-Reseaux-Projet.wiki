## Serveur VoIP

Nous avons commencé par installer Asterisk pour pouvoir installer le serveur VoIp.

Après plusieurs heures de recherches, Nous avons réussi à correctement installé le serveur pour faire fonctionner les téléphones par adresse Ip. Le premier but étant qu’ils puissent s’appeler entre eux ! 

Ensuite, nous avons dû suivre les quelques demande du client. 

Par exemple tout d’abord, tous les employés peuvent s’appeler entre eux, que ça soit à l’intérieur ou extérieur de l’entreprise. 

Ils auront quasiment tous droit à un post téléphone fixe à leur bureau dans chaque pièce.

Si quelqu’un désire contacter le directeur, il sera automatiquement d’abord dirigé vers le secrétariat.

Et pour finir, tous les employés auront droit à une boîte vocale.


### Programme utilisé : Astérisk
Asterisk est un autocommutateur téléphonique privé libre et  pour systèmes GNU/Linux. Il permet, entre autres, la messagerie vocale, les files d'attente, les agents d'appels, les musiques d'attente et les mises en garde d'appels, la distribution des appels.

### Fichier users.conf
Voici un exemple de la configuration de deux utilisateurs dans le fichier users.conf.

On remarque les caractéristiques de base d’un utilisateur : son nom, pseudo, mot de passe, numéro de boite vocale ainsi que le "context". On peut avoir plusieurs "context" avec des utilisateurs différents pour regrouper en catégories.
![](https://github.com/thibauth01/AdminSys-Reseaux-
Projet/blob/master/Rapport%20Admin/Screen_Wiki/Screen_extensions.png)

### Fichier extensions.conf
Voici un extrait du fichier extensions.conf.

![](https://github.com/thibauth01/AdminSys-Reseaux-Projet/blob/master/Rapport%20Admin/Screen_Wiki/Screen_user.png)
