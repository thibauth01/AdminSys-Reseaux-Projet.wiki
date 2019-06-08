Nous allons tout d’abord créer 2 adresses mails pour l’entreprise

* * 1. admin@woodytoys.be
* * 2. L’administrateur du service
* * 1. contact@woodytoys.be
* * 2. Le secrétariat 
* * 1. b2b@woodytoys.be
* * 1. Le service commercial
* * 1. direction@woodytoys.be
* * 1. La direction
* * 1. ouvrier@woodytoys.be
* * 1. Le service ouvriers
* * 1. comptable@woodytoys.be
* * 1. Le service comptables



Ensuite, nous créerons une adresse mail pour chaque employé 
-      Nom.service@wt2.ephec-ti.be
Lors de la mise en place du service mail, nous devons procéder de manière incrémentale.Nous devons tout d’’abord, valider l’envoi d’un mail entre deux employés depuis le serveur, puis depuis deux postes du réseau interne, puis l’envoi de mail vers l’extérieur, et enfin, la réception d’un mail envoyé́ de l’extérieur vers une adresse WoodyToys. 
 
Pour permettre l’envoie des emails, nous avons tout d’abord un protocole smtp alors que pour la réception, nous avons deux protocoles, imap et pop3.
 
On a effectivement dû aussi rajouter une entrée MX dans le DNS pour pouvoir rendre accessible notre serveur mail de l’extérieur.
 
Pour finir, Nous devions plus que créer les adresse mail pour les employés et pour qu’ils puissent lire leurs mails n’importe où. 
