# Sécurisation des VPS (PuTTY & PuTTYgen)

1.	Lancez PuTTYgen, sélectionnez RSA, cliquer sur Generate puis déplacez votre souris dans le cadre aléatoirement pour générer la clef
2.	Une fois la clef générée, entrez un PassPhrase pour plus de sécurité
3.	Enregistrez la clef public et privée en cliquant sur save public key et save private key, puis quitter PuTTYgen
4.	Ouvrez votre fichier contenant la clef public et copiez cette clef dans un fichier texte 
5.	Lancez PuTTY, entrez l’adresse IP du serveur et sélectionnez SSH avant de cliquer sur Open.
6.	Une fois sur le serveur, Connectez vous en mode root grâce au mot de passe se trouvant dans le fichier Acces_VPS.png
7.	Créez-vous un compte utilisateur avec la commande adduser [username] et puis entrez un mot de passe fort ! Créez aussi un compte utilisateur pour la prof : adduser vvandens avec le mot de passe adminEphec2019
8.	Connectez-vous a votre compte utilisateur et créer un dossier .ssh avec la commande mkdir .ssh 
9.	Entrez dans ce fichier avec cd .ssh puis lancer nano
10.	Ouvrez votre clef public sauvée précédemment dans le fichier texte et copiez là /!\/!\ vous devez supprimer et ajouter du texte pour obtenir une clef sur 1 seule ligne et sous cette forme : 
ssh-rsa AAAAB3Nza(puis la suite des caractères)==  user@nom_de_votre_serveur

11.	Collez cette clef dans nano puis ctrl+x pour quitter et y pour enregistrer.
12.	Enregistrez ce fichier au nom de authorized_keys
13.	Ensuite quittez le dossier .ssh (cd ..)et entrez la commande chmod 700 .ssh pour limiter l’accès au dossier
14.	Répétez les étapes 8-13 pour le compte vvandens (La clef public se trouve sur Moodle)
15.	Pour le compte vvandens revenez en arrière(cd ..)  pour aller dans le fichier etc/sudoers et ajoutez-y la ligne ‘vvandens     ALL=(ALL) ALL’ en dessous de ‘root     ALL=(ALL) ALL’
16.	Pour finir, tester la connexion SSH en ouvrant PuTTY, Entrez l’adresse IP et dans l’onglet Connexion/SSH/Auth cliquer sur Browse pour aller chercher votre clef privée. Lancez la connexion, entrez votre login et votre PassPhrase.
17.	Désactiver l’authentification par mdp et root: allez dans etc/sshd_config, mettre PermitRootLogin à NO et passwordAuthentification à NO
18.	sudo service ssh restart
19.	Voilà vous êtes connectez en SSH !
