Maintenant parlons de choses un peu plus concrètes : quelles technos utiliser ?
Pour rendre ce scénario réalisable, voici les technos et logiciels que je propose :

* **Debian** 6.0 pour OS : Elle fonctionne très bien pour Sheeva Plug et est réputé robuste et sécure.
* **Lighttpd** : serveur web léger pour accueillir les applications.
* **Django** : c’est un très bon framework pour développer des applications webs. L’ajout de modules au sein de l’application est très aisé à réaliser.
* **Couchdb** : base de données non relationelle réplicable facilement et gérant bien le versionnement. Ce qui à mon avis sera sans doute utile pour des cas d’utilisation plus évoluées.
* **jQuery** : pour réaliser des interfaces sexys.

Ceci implique que le script d’installion  décrit dans le scénario d’utilisation effectuera les opérations suivantes :

* installation lighttpd
* installation démon lighttpd (pour le démarrer à chaque reboot du serveur)
* installation couchdb
* installation python
* installation pil (pour gérer les images dans python)
* installation django
* installation jquery
* installation neweb
* Paramétrages lighttpd
* Paramétrages couchdb
* Paramétrages django
* Paramétrages Newebe


