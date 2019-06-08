Nous allons tout d’abord créer 6 adresses mails pour l’entreprise.

Ensuite, nous créerons une adresse mail pour chaque employé.
-      Nom.service@wt2.ephec-ti.be
Lors de la mise en place du service mail, nous devons procéder de manière incrémentale.Nous devons tout d’’abord, valider l’envoi d’un mail entre deux employés depuis le serveur, puis depuis deux postes du réseau interne, puis l’envoi de mail vers l’extérieur, et enfin, la réception d’un mail envoyé́ de l’extérieur vers une adresse WoodyToys. 
 
Pour permettre l’envoie des emails, nous avons tout d’abord un protocole smtp alors que pour la réception, nous avons deux protocoles, imap et pop3.
 
On a effectivement dû aussi rajouter une entrée MX dans le DNS pour pouvoir rendre accessible notre serveur mail de l’extérieur.
 
Pour finir, Nous devions plus que créer les adresse mail pour les employés et pour qu’ils puissent lire leurs mails n’importe où.

### Services Proposés: PostFix & Dovecot 
### Programme utilisé : PostFix
Postfix est un serveur de messagerie électronique et un logiciel libre développé par Wietse Venema et plusieurs contributeurs. Il se charge de la livraison de courriers électroniques (courriels) et a été conçu comme une alternative plus rapide, plus facile à administrer et plus sécurisée que l'historique Sendmail.
# Fonctionnement Vue Technique