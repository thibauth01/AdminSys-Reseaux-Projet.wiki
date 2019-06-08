# Fonctionnement Vue Client
Nous allons tout d’abord créer 2 adresses mails pour l’entreprise

*  admin@wt2.ephec-ti.be
   *  L’administrateur du service
*  contact@wt2.ephec-ti.be
   *  Le secrétariat 
*  b2b@wt2.ephec-ti.be
   *  Le service commercial
*  direction@wt2.ephec-ti.be
   *  La direction
*  ouvrier@wt2.ephec-ti.be
   *  Le service ouvriers
*  comptable@wt2.ephec-ti.be
   *  Le service comptables



Ensuite, nous créerons une adresse mail pour chaque employé 
`Nom.service@wt2.ephec-ti.be`

Lors de la mise en place du service mail, nous devons procéder de manière incrémentale.Nous devons tout d’’abord, valider l’envoi d’un mail entre deux employés depuis le serveur, puis depuis deux postes du réseau interne, puis l’envoi de mail vers l’extérieur, et enfin, la réception d’un mail envoyé́ de l’extérieur vers une adresse WoodyToys. 
 
Pour permettre l’envoie des emails, nous avons tout d’abord un protocole smtp alors que pour la réception, nous avons deux protocoles, imap et pop3.
 
On a effectivement dû aussi rajouter une entrée MX dans le DNS pour pouvoir rendre accessible notre serveur mail de l’extérieur.
 
Pour finir, Nous devions plus que créer les adresse mail pour les employés et pour qu’ils puissent lire leurs mails n’importe où. 

# Fonctionnement Vue Technique

Nous allons tout d’abord créer 6 adresses mails pour l’entreprise.

Ensuite, nous créerons une adresse mail pour chaque employé.
-      Nom.service@wt2.ephec-ti.be
Lors de la mise en place du service mail, nous devons procéder de manière incrémentale.Nous devons tout d’’abord, valider l’envoi d’un mail entre deux employés depuis le serveur, puis depuis deux postes du réseau interne, puis l’envoi de mail vers l’extérieur, et enfin, la réception d’un mail envoyé́ de l’extérieur vers une adresse WoodyToys. 
 
Pour permettre l’envoie des emails, nous avons tout d’abord un protocole smtp alors que pour la réception, nous avons deux protocoles, imap et pop3.
 
On a effectivement dû aussi rajouter une entrée MX dans le DNS pour pouvoir rendre accessible notre serveur mail de l’extérieur.
 
Pour finir, Nous devions plus que créer les adresse mail pour les employés et pour qu’ils puissent lire leurs mails n’importe où.
