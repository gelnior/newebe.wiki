Voici les technos et logiciels que je propose :

* **Debian** 6.0 pour OS : Elle fonctionne très bien pour Sheeva Plug et est réputé robuste et sécure.
* **Lighttpd** : serveur web léger pour donner accès à Django.
* **Django** : c’est un très bon framework pour développer des applications webs. L’ajout de modules au sein de l’application est très aisé à réaliser.
* **Couchdb** : base de données non relationelle réplicable facilement, fonctionnant en mode déconnecté et gérant bien le versionnement. Ce qui à mon avis sera sans doute utile pour des cas d’utilisation plus évolués.
* **jQuery** : pour réaliser des interfaces sexys.

Bibliothèques Javascript :

* **jQuery-ui** : pour les widgets UI.
* **date.js** : pour une gestion des dates aisée.
* **JavascriptMVC** : pour organiser le code côté interface.

Bibliothèques Python :

* **simplejson** : pour le parsing et la génération de données au format JSON (intégrée à Django).
* **couchdbkit** : interfaçage entre Couchdb et Python.


Ceci implique que le script d’installion  décrit dans le scénario d’utilisation effectuera les opérations suivantes :

* installation Lighttpd
* installation démon Lighttpd (pour le démarrer à chaque reboot du serveur)
* installation Couchdb
* installation Python
* installation Pil (pour gérer les images dans python)
* installation Django
* installation Jquery
* installation Newebe
* Paramétrages Lighttpd
* Paramétrages Couchdb
* Paramétrages Django
* Paramétrages Newebe


