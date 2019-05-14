Durant ce projet, nous proposons une architecture qui permet la mise en place de trois services web (un site statique en HTML/CSS pour le site vitrine, et de sites dynamiques en PHP/MySQL pour l’ERP et le site de vente en ligne) qui utilisent comme adresse le domaine de base : woodytoys.be, afin de pouvoir mettre le site “www.woodytoys.be” en ligne.

Le site web nous est fourni, nous ne devons donc pas le programmer mais il faut cependant mettre en place des solutions pour pouvoir l’héberger.

Pour la partie intranet, il nous est également demandé que le PC employé ait accès à l’internet et à l’intranet. Cependant, nous devons encore améliorer le serveur pour qu’un employé en voyage puisse avoir accès à l’intranet avec un login et un mot de passe.

Plus concrètement, nous devons mettre en place les trois sites suivants :
-	Un site global : www.wt2.ephec-ti.be qui doit être disponible et joignable depuis internet.
-	Un site B2B : b2b.wt2.ephec-ti.be qui doit également être joignable depuis internet.
Le serveur responsable du site B2B doit pouvoir contacter le service de base de données qui permettra de gérer les commandes en ligne.
-	Un site intranet :  intranet.wt2.ephec-ti.be et également la base de données qui doivent être accessibles depuis un poste employé et non depuis l’internet. Nous pouvons éventuellement faire une connexion à distance avec un login et un mot de passe, pour permettre aux employés en voyage à l’étranger de pourvoir également se connecter sur les serveurs intranet.

Nous devons aussi mettre en place une infrastructure mail fournissant : 
-	Une adresse mail à chaque employé (client mail classique) 
-	Une adresse pour la secrétaire : contact@wt2.ephec-ti.be 
-	Une adresse pour les commerciaux : b2b@wt2.ephec-ti.be




L’entreprise sera accessible en VoIP depuis Internet, afin que des clients puissent la contacter. L’adresse de contact sera contact@woodytoys.be. Les appels devront donc aboutir sur le poste de la secrétaire. 
Les employés de l’entreprise pourront communiquer entre eux, à l’intérieur de l’entreprise, mais également depuis l’extérieur dans le cas des commerciaux. 

Voici ci-dessous plus précisément les détails de la téléphonie IP qui sera mise en place :
-	Les ouvriers : Ils disposeront d’un poste de téléphonie IP dans leur atelier et dans le hangar pour joindre les autres départements internes. 
-	La secrétaire : Elle dispose d’un ordinateur sur lequel se trouve un softphone, lui permettant de contacter n’importe qui. 
-	Le service comptable : Ils disposent d’un numéro unique permettant de joindre le premier comptable disponible, ainsi que d’un numéro spécifique par bureau. Les comptables peuvent joindre l’extérieur et tout le monde en interne à l’exception du directeur.
-	Les commerciaux : Ils peuvent joindre l’extérieur et tout le monde en interne à l’exception du directeur également. Ils disposent de smartphones avec lesquels ils pourront téléphoner en déplacement. 
-	Concernant la direction : Ils auront un numéro qui peut joindre tous les autres postes internes ainsi que l’extérieur. Comme demander, on ne sera pas directement sonner à la direction, on sera obligé de passer par le secrétariat avant !
-	Il y aura une boîte vocale pour chaque employé également. 
