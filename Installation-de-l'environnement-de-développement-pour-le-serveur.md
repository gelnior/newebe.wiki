### Environnement de développement pour Ubuntu 10.4

Dépendances
python >= 2.6
django >= 1.2
couchdb >= 0.11.0
coucdbkit >= 0.4.8

1. Installer les packages suivants : 

    python python-django python-couchdbkit couchdb git

Vous pouvez auss installer *Couchbkit* via easy_install:

    easy_install -U Couchdbkit

2. Créer une base de données  *Couchdb* appellé *newebe* via Futon (http://localhost:5984/_utils).

3. Rappatrier le projet  Newebe depuis *Github* :

     git clone http://github.com/gelnior/newebe.git 

4. Change following constants in settings.py:

MEDIA_ROOT (path to your media directory).
TEMPLATE_DIRS (path to your template directory).

5. In Newebe directory run:
python manage.py syncdb

6. Then, still in Newebe directory run:
python manage.py runserver

7. In your browser, connect to http://localhost:8000/ and check if everything
is fine.
