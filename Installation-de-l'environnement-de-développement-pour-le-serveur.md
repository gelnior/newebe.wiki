### Environnement de développement pour Ubuntu 10.4

**Dépendances**

* python >= 2.6
* django >= 1.2
* couchdb >= 0.11.0
* coucdbkit >= 0.4.8
* tornado >= 1.2.0
* markdown >= 2.0.0
* lettuce >= 0.1.9 (tests)
* lxml >= 2.2.0 (tests)

**Installation**

1) Installer les packages suivants : 

    python python-setuptools python-pycurl python-daemon couchdb git

Via easy_install installer couchdbkit, django et tornado :

    easy_install couchdbkit django tornado markdown lettuce

2) Rappatrier le projet  Newebe depuis *Github* :

    git clone git://github.com/gelnior/newebe.git

3) Se placer dans le répertoire Newebe et lancer la commande suivante pour que la base de données soit configurée automatiquement :

    python syncdb.py

4) Mettre à jour le fichier *settings.py* si vous souhaitez changer le port ou le nom de la base de données utilisée. Pour cela modifier les variables : *TORNADO_PORT* et *COUCHDB_DB_NAME*. Par défaut le port est 8000 et la base de données est *newebe*.

5) Donner la valeur *True* à la variable *DEBUG* du fichier *settings.py*.

6) Démarrer le serveur :

    python newebe_server.py