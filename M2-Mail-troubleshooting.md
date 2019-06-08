## Serveur Mail
Bien évidemment, les mots de passe utilisés devront être complexes à trouver pour augmenter la difficulté.
### Risques
Il peut avoir un risque de spam! Nous pouvons par la suite faire la démarche pour empêcher ce spam et détecter les adresses mails concernés.  

Un pirate peut se servir de cette faille pour se faire passer pour vous ou un membre de votre organisation afin de soutirer des informations à vos clients/correspondants. 

A l’évidence, l’émission de messages non sollicités sous votre nom peut nuire à votre image ou l’image de votre entreprise.

Cela peut s’avérer également catastrophique d’un point de vue technique car votre boîte mail peut se retrouver inondée de milliers de messages d’erreurs si une attaque de spam est menée avec votre adresse. Ce type d’attaque est particulièrement difficile à bloquer car les e-mails parviennent souvent d’un grand nombre de serveurs différents et cela peut mener un serveur de messagerie à la panne complète.


→ Pour se protéger de ces risques, plusieurs systèmes d’authentification du nom de domaine de l’expéditeur d’un message ont été créés. En voici quelques-uns :

* SPF (Sender Policy Framework)
* Sender ID
* DKIM (Domain Keys Identified Mail)

### Solutions
Nous pouvons éventuellemet rajouter quelques solutions pour la sécurisation d’un serveur mail :
* Filtre anti-spam
* S/MIME : permet de signer et/ou de chiffrer des messages mail.
* PGP : logiciel de cryptographie permettant la confidentialité et l’intégrité des données.
* Proxies Mail : utile en DMZ pour isoler les serveurs mails eux-mêmes de l’internet.
* Proxy SMTP : Filtrage des spam et virus en inbound et filtrage des spam sortant en outbound.

***
## Commandes
### Problèmes Mails
`dig mx`