Voici les technos et logiciels que je propose :

**Logiciels**

* **Tornado** : serveur web léger pour donner accès à Django, gérer les envois de requêtes à d'autres Newebes et gèrer l'affichage temps réel dans le navigateur.
* **Django** : c’est un très bon framework pour développer des applications webs. L’ajout de modules au sein de l’application est très aisé à réaliser. <= A revoir peut être inutile maintenant que Tornado est en place.
* **Couchdb** : base de données légère non relationelle réplicable facilement et partitionnable facilement et gérant bien le versionnement. 
* **Javascript** : pour développer la partie client (interface web).
* **Coffee Script** : pour coder en javascript plus facilement
* **Debian** 6.0 pour OS : Elle fonctionne très bien pour Sheeva Plug et est réputé robuste et sécure (elle n'est pas obligatoire mais sert de distribution de référence).

**Bibliothèques Javascript**

* **jQuery** : pour réaliser des interfaces sexys.
* **jQuery-ui** : pour les widgets UI.
* **date.js** : pour une gestion des dates aisée.
* **Backbone.js** : pour organiser le code côté interface.
* **Underscore.js** : pour des fonctions sur les listes (dépendance backbone.js).
* **json2.js** : pour la manipulation de JSON (dépendance backbone.js).

**Bibliothèques Python**

* **simplejson** : pour le parsing et la génération de données au format JSON (intégrée à Django).
* **daemon** : pour lancer le newebe en mode "daemon" (qui tourne en tâche de fond).
* **couchdbkit** : interfaçage entre Couchdb et Python.
* **restkit** : dépendance couchdbkit
* **pycurl** : dépendance tornado


