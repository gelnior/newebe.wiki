### Environnement de développement pour Ubuntu 10.4

NB : Cette installation suppose que vous n'avez pas déjà un serveur web utilisant le port 80.

**Dépendances**

* Python >= 2.6
* Django >= 1.2
* Couchdb >= 0.11.0
* Coucdbkit >= 0.4.8
* Flup
* Nginx

**Installation**

1) Installer les packages suivants : 

    python python-django python-couchdbkit couchdb git

Vous pouvez auss installer *Couchbkit* via easy_install :

    easy_install -U Couchdbkit

Installer Flup si nécessaire (un message explicite apparait) :

     easy_install -U flup

2) Créer une base de données  *Couchdb* appellée **newebe** via *Futon* (http://localhost:5984/_utils).

3) Rappatrier le projet  Newebe depuis *Github* :

    git clone http://github.com/gelnior/newebe.git 

5) Se placer dans le répertoire Newebe et lancer pour que la base de données soit configurée automatiquement :

    python manage.py syncdb

6) Toujours dans le même répertoire démarrer le serveur avec la commande suivante :

    python manage.py runserver

7) Installer Nginx : 
    
    apt-get install nginx

8) Configurer Django pour qu'ils s'exécutent en mode Fast CGI :

Mettre à jour les variables *PROJDIR* et *PIDFILE* du fichier *deploy/newebe* afin qu'elles pointent sur l'emplacement du Newebe installé.

    cp deploy/newebe /etc/init.d/newebe
    chmod 755 /etc/init.d/newebe

9) Mettre à jour le chemin situé après *location /static* dans le fichier *deploy/nginx-default* afin qu'il pointe sur l'emplacement du Newebe installé.
Le chemin positionné par défaut est */home/newebe/newebe*. Par exemple si votre Newebe est situé sur /home/gelnior/apps/newebe/, c'est ce chemin qui doit apparaitre :

    location /static {
        root  /home/gelnior/apps/newebe;
        autoindex on;
    }

Configurer Nginx sur l'application newebe en écrasant le fichier de configuration utilisé par défaut.

    cp deploy/nginx-default /etc/nginx/sites-enabled/default


10) Démarrer le serveur :
    /etc/init.d/newebe start
    /etc/init.d/nginx start

11) Avec un navigateur se connecter à l'URL http://localhost/ et vérifier que tout fonctionne bien.
