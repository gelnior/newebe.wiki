NB : Cette installation suppose que vous n'avez pas déjà un serveur web utilisant le port 80.

**Dépendances**

* Python >= 2.6
* Couchdb >= 0.11.0
* Coucdbkit >= 0.4.8
* Tornado >= 1.2.0
* Markdown >= 2.0.0

**Installation**

1) Installer les packages suivants (Git, Python et Couchdb): 

    apt-get install python python-setuptools python-pycurl python-daemon couchdb git

Via easy_install installer couchdbkit, markdown et tornado :

    easy_install couchdbkit tornado markdown

2) Rappatrier le projet  Newebe depuis *Github* :

    git clone git://github.com/gelnior/newebe.git

3) Se placer dans le répertoire Newebe et lancer la commande suivante pour que la base de données soit configurée automatiquement (assurez vous que la base soit bien démarée) :

    python syncdb.py

4) Mettre à jour le fichier *settings.py* si vous souhaitez changer le port ou le nom de la base de données utilisée. Pour cela modifier les variables : *TORNADO_PORT* et *COUCHDB_DB_NAME*. Par défaut le port est 8000 et la base de données est *newebe*.

4 bis) Mettre à jour le fichier déploiement (deploy/newebe) en précisant bien la variable *NEWEBE_PATH* et *PIDFILE* pour qu'elles pointent vers le dossier où est installé votre newebe.

5) Copier le fichier deploy/newebe dans le dossier /etc/init.d/ et lui donner les droits en exécution

    cp deploy/newebe /etc/init.d
    chmod +x /etc/init.d/newebe

6) Démarrer le serveur newebe.

    /etc/init.d/newebe start 

7) Avec un navigateur se connecter à l'URL http://localhost:*port*/ (remplacer *port* par la valeur donnée à *TORNADO_PORT* et vérifier que tout fonctionne bien.
