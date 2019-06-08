## Serveur Web - DNS
Nous allons utiliser le Protocole HTTPS. (Nous devrons valider un certificat de sécurité). Plus de sécurité avec le protocole HTTPS, toutes les données sont chiffrées.

Nous ne l’avons pas encore installé mais cela est prévu prochainement.


Nous allons utiliser Fail2Ban pour sécuriser les serveurs.

### Risques
Voici plusieurs risques d’attaque liés au DNS :

* Interception de paquets : l’auteur modifie alors le paquet pour par exemple falsifié la réponse.
* Corruption des données du serveur : pour faire du cache-poisoning ou la mise en avant d’un service commercial.
* Déni de services : généralement dû a une surcharge de serveur.
### Solutions
La meilleur solution pour la sécurisation d’un DNS reste à l’heure actuelle DNSSec.


DNSSec est un protocole de sécurité qui permet la signature cryptographie des enregis- trements DNS.
***
## Commandes
### Problèmes Web
`dig b2b.wt2.ephec-ti.be		`

`dig www.wt2.ephec-ti.be		`

`dig intranet.wt2.ephec-ti.be		`

`nmap 	`

### Problèmes DNS
`ping + serveur up ?`

`test DNS avec dig pour check au niveau du fichier de config `

`nmap ! remarque que les ports 80 et 443 ne sont pas up `

`en config listen local uniquement`


