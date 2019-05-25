Service web utilisé : **APACHE2**

## Fichiers de configs

-> [B2B](https://github.com/thibauth01/AdminSys-Reseaux-Projet/blob/master/Apache/config/b2b.wt2.ephec-ti.be.conf)

-> [Intranet](https://github.com/thibauth01/AdminSys-Reseaux-Projet/blob/master/Apache/config/intranet.wt2.ephec-ti.be.conf)

-> [Vitrine](https://github.com/thibauth01/AdminSys-Reseaux-Projet/blob/master/Apache/config/www.wt2.ephec-ti.be.conf)
***

Service Web utilisé: Apache2

---------Fichier html----------

  -> [B2B](https://github.com/thibauth01/AdminSys-Reseaux-Projet/blob/master/Apache/www/b2b/index.html) (/var/www/b2b/index.html)

  -> [Intranet](https://github.com/thibauth01/AdminSys-Reseaux-Projet/blob/master/Apache/www/intranet/index.html) (/var/www/intranet/index.html)

  -> [Vitrine](https://github.com/thibauth01/AdminSys-Reseaux-Projet/blob/master/Apache/www/vitrine/index.html) (/var/www/vitrine/index.html)

--------------------------------  
-----------Config---------------

  -> [B2B](https://github.com/thibauth01/AdminSys-Reseaux-Projet/blob/master/Apache/config/b2b.wt2.ephec-ti.be.conf) (/etc/apache2/sites-available/b2b.wt2.ephec-ti.be.conf)
  
  -> [Intranet](https://github.com/thibauth01/AdminSys-Reseaux-Projet/blob/master/Apache/config/intranet.wt2.ephec-ti.be.conf) (/etc/apache2/sites-available/intranet.wt2.ephec-ti.be.conf)
  
  -> [Vitrine](https://github.com/thibauth01/AdminSys-Reseaux-Projet/blob/master/Apache/config/www.wt2.ephec-ti.be.conf) (/etc/apache2/sites-available/wt2.ephec-ti.be.conf)
  
  ----------------------------
  Rendre accessible:
 - a2ensites `b2b.wt2.ephec-ti.be`
 - a2ensites `intranet.wt2.ephec-ti.be`
 - a2ensites `www.wt2.ephec-ti.be`
- service apache2 restart