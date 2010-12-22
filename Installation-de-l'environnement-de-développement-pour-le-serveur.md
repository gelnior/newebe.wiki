### Environnement de développement pour Ubuntu 10.4

**Dépendances**

* python >= 2.6
* django >= 1.2
* couchdb >= 0.11.0
* coucdbkit >= 0.4.8

**Installation**

1) Installer les packages suivants : 

    python python-django python-couchdbkit couchdb git

Vous pouvez auss installer *Couchbkit* via easy_install :

    easy_install -U Couchdbkit

2) Créer une base de données  *Couchdb* appellée **newebe** via *Futon* (http://localhost:5984/_utils).

3) Rappatrier le projet  Newebe depuis *Github* :

    git clone http://github.com/gelnior/newebe.git 

4) Changer les constantes suivantes dans settings.py : 

    MEDIA_ROOT (chemin vers le répertoir des médias (fichiers statiques)).
    TEMPLATE_DIRS (chemin vers le répertoir des templates).

5) Se placer dans le répertoire Newebe et lancer pour que la base de données soit configurée automatiquement :

    python manage.py syncdb

6) Toujours dans le même répertoire démarrer le serveur avec la commande suivante :

    python manage.py runserver

7) Avec un navigateur se connecter à l'URL http://localhost:8000/ et vérifier que tout fonctionne bien.
