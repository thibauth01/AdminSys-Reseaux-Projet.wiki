## Etat d’avancement
### Schéma Logique


![](https://github.com/thibauth01/AdminSys-Reseaux-Projet/blob/master/Rapport%20Admin/Mission%202/Diagram_Logical.png?raw=true)

### Schéma Physique

![](https://github.com/thibauth01/AdminSys-Reseaux-Projet/blob/master/Rapport%20Admin/Mission%202/Schéma%20Physique.png?raw=true)

### Serveur Web

Les 3 sites de l’entreprise ainsi que la configuration des services web ont été mis en place sur un VPS.
* `intranet.wt2.ephec-ti.be`
* `b2b.wt2.ephec-ti.be`
* `www.wt2.ephec-ti.be`



### Serveur DNS

Bind9 a été installé avec docker sous un autre VPS et configuré avec comme Name Server : ns.wt2.ephec-ti.be. 
Le serveur DNS fonctionne pour les requêtes internes et externes grâce à des views.
Seul le réseau interne a accès à intranet.wt2.ephec-ti.be


## Serveur Mail

Nous allons tout d’abord créer 2 adresses mails pour l’entreprise
-	contact@woodytoys.be	
o	Qui sera gérée par le secrétariat
-	b2b@woodytoys.be
o	Qui sera gérée par les commerciaux
Ensuite, nous créerons une adresse mail pour chaque employé 
-	Nom.prenom@wt2.ephec-ti.be
Lors de la mise en place du service mail, nous devons procéder de manière incrémentale. Nous devons tout d’’abord, valider l’envoi d’un mail entre deux employés depuis le serveur, puis depuis deux postes du réseau interne, puis l’envoi de mail vers l’extérieur, et enfin, la réception d’un mail envoyé́ de l’extérieur vers une adresse WoodyToys. 

Pour permettre l’envoie des emails, nous avons tout d’abord un protocole smtp alors que pour la réception, nous avons deux protocoles, imap et pop3.

On a effectivement du aussi rajouter une entrée MX dans le DNS pour pouvoir rendre accessible notre serveur mail de l’extérieur.

Pour finir, Nous devions plus que créer les adresse mail pour les employés et pour qu’ils puissent lire leurs mails n’importe où. 


## Serveur VoIp

L’entreprise sera accessible en VoIP depuis Internet, afin que des clients puissent la contacter. L’adresse de contact sera contact@woodytoys.be. Les appels devront donc aboutir sur le poste de la secrétaire. 
Les employés de l’entreprise pourront communiquer entre eux, à l’intérieur de l’entreprise, mais également depuis l’extérieur dans le cas des commerciaux. 

Voici ci-dessous plus précisément les détails de la téléphonie IP qui sera mise en place :
-	Les ouvriers : Ils disposeront d’un poste de téléphonie IP dans leur atelier et dans le hangar pour joindre les autres départements internes. 
-	La secrétaire : Elle dispose d’un ordinateur sur lequel se trouve un softphone, lui permettant de contacter n’importe qui. 
-	Le service comptable : Ils disposent d’un numéro unique permettant de joindre le premier comptable disponible, ainsi que d’un numéro spécifique par bureau. Les comptables peuvent joindre l’extérieur et tout le monde en interne à l’exception du directeur.
-	Les commerciaux : Ils peuvent joindre l’extérieur et tout le monde en interne à l’exception du directeur également. Ils disposent de smartphones avec lesquels ils pourront téléphoner en déplacement. 
-	Concernant la direction : Ils auront un numéro qui peut joindre tous les autres postes internes ainsi que l’extérieur. Comme demander, on ne sera pas directement sonner à la direction, on sera obligé de passer par le secrétariat avant !
-	Il y aura une boîte vocale pour chaque employé également. 
