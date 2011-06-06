## Overview

Newebe suit l'architecture suivante :

* La partie client se base sur du javascript et s'affiche dans un navigateur.
* Le serveur web accueille les requêtes du client et communique avec les autres Newebes en se basant sur des services REST.
* Le serveur web donne accès aux données de manière avancée : flux RSS, affichage HTML, json... tout en 
assurant le travail de base d'un serveur : sécurité, logging...
* La base de données gère les données et la réplication.

## Client

La partie client se base sur un mode MVC un peu biaisé :

* Le modèle permet de manipuler les données localement et de transmettre les actions effectuées au serveur.
* La vue construit les widgets et les positionne. Elle réagit aux événements provenant du navigateur.
* Le contrôleur décide des actions à entreprendre en fonction des routes tapées dans l'URL.

### Organisation des modules

Un module principale permet de gérer le compte utilisateur et d'accéder aux autres application via un menu situé en haut de la page. Lorsqu'on passe d'un onglet à un autre, si le module correspondant n'a pas été chargé, la page le contenant est rappatriée depuis le serveur puis affichée. Si elle est déjà chargée, elle est simplement affichée tandis que la page précédente est masquée.

Chaque page d'application est gérée par un module spécifique. Les modules clients sont : 

* Profile : pour gérer les informations du profil : nom, URL et description.
* Contact : pour ajouter et supprimer des contacts.
* News : Pour publier des micro posts.
* Activities : Pour afficher l'activité du propriétaire du newebe et de ses contacts.

## Serveur

Le serveur propose des webservices REST pour permettre aux autres newebes d'interagir et à n'importequel type de client d'accéder aux données.

### Appels client

Le serveur reçoit les requêtes clients :

* Il vérifie leur validité.
* Si tout va bien et que des données sont à créer il enregistre les données dans la base.
* Transmet la réponse appropriée (erreur, succès, données réclamées...).
* Envoie les informations aux contacts de confiance dans les cas de partage : publication d'un post, changement de profil...

Il gère aussi les requêtes de type "long polling" pour permettre de gérer l'affichage en temps réel des données dans l'interface web.

### Page HTML 

Il fournit aussi les pages HTML principales de l'application. Celles ci possèdent les widgets de base (champs textes, liens...) et le layout. Le contenu est rempli dynamiquement par la partie client qui le fera une fois les données récupérées. 
Ainsi l'affichage d'une application se fait en deux temps : le rappatriement de l'ossature de la page, puis le rappatriement des données.

### Appels depuis un autre serveur Newebe

Le serveur réceptionne les appels des autres Newebes : notamment pour la création, la modification et la suppression de documents.

## Base de données 

La base de données se base sur des documents et des fonctions. Grossièrement résumé, chaque table est construite par deux fonctions :

* La fonction map pour lister les éléments et les ordonner.
* La fonction reduce pour réaliser des agrégats.

Chaque table renvoie des listes de documents ainsi décrites au format JSON.

Tous les accès à la base se font via l'API Couchdbkit. Couchdbkit se comporte comme une sorte d'ORM qui permet de décrire son modèle de données, de réaliser toutes les opérations habituelles sur un objet (création, modification et suppression) et de récupérer les résultats des tables en appliquant quelques paramètres (nombre de lignes renvoyées, conditions...).

Couchdb offre également des fonctionnalités de réplications et de notifications de changement non exploitées aujourd'hui mais qui auront leur intérêt plus tard (ex: synchronisation avec un téléphone).

Il est très difficile de résumer Couchdb en quelques lignes. Voici deux liens offrant plus d'informations :

* [[Livre Couchdb|http://guide.couchdb.org/]] 
* [[Aide Couchdbkit Django|http://couchdbkit.org/docs/django-extension.html]]