### Environnement de développement pour Ubuntu 10.4

NB : Cette installation suppose que vous n'avez pas déjà un serveur web utilisant le port 80.

**Dépendances**

* Python >= 2.6
* Django >= 1.2
* Couchdb >= 0.11.0
* Coucdbkit >= 0.4.8
* Flup
* Tornado >= 1.2.0

**Installation**

1) Installer les packages suivants : 

    python python-setuptools python-pycurl couchdb git

Vous pouvez aussi installer *Couchbkit* via easy_install :

    easy_install Couchdbkit django tornado

Installer Flup si nécessaire (un message explicite apparait) :

     easy_install -U flup

2) Rappatrier le projet  Newebe depuis *Github* :

    git clone git://github.com/gelnior/newebe.git

3) Se placer dans le répertoire Newebe et lancer pour que la base de données soit configurée automatiquement :

    python manage.py sync_couchdb

4) Copier le fichier deploy/newebe dans le dossier /etc/init.d/ et lui donner les droits en exécution

    chmod +x /etc/init.d/newebe

4) Démarrer le serveur newebe.

    /etc/init.d/newebe start 

5) Avec un navigateur se connecter à l'URL http://localhost/ et vérifier que tout fonctionne bien.
