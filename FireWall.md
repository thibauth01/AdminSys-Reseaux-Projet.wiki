FireWall utilisé :  **UFW**

***
1. Installer UFW

   `sudo apt-get install ufw`

2. Autoriser les sorties et bloquer les entrees

   `sudo ufw default deny incoming`

   `sudo ufw default allow outgoing`


3. Autoriser la connexion ssh

   `sudo ufw allow ssh`  ou  `sudo ufw allow 22`

4. Activer UFW 

    `sudo ufw enable`

5. Autoriser d'autres ports

   `sudo ufw allow [n°Port]` 

6.Bloquer des ports 

      `sudo ufw deny [n°Port]`