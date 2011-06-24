Voici les technos et logiciels utilisés par Newebe :

**Logiciels**

* **Tornado** : serveur web pour gérer l'accès aux données du newebe, les envois de requêtes à d'autres Newebes et l'affichage temps réel dans le navigateur.
* **Couchdb** : base de données légère non relationelle réplicable facilement et partitionnable facilement et gérant bien le versionnement. 
* **Javascript** : pour développer la partie client (interface web).
* **Coffee Script** : pour coder en javascript plus facilement
* **Stylus** : pour coder les feuilles de style plus facilement
* **Cake** : pour générer un unique fichier javascript
* **UglifyJS** : pour optimiser la taille du code javascript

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
* **markdown** : pour faire du rendu markdow côté serveur (dépendance temporaire)



