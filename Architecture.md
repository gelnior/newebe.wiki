## Overview

Newebe suit une architecture classique qu'on peut retrouver sur n'importequel site web :

* La partie client se base sur du javascript et s'affiche dans un navigateur.
* Le serveur communique avec les autres serveurs Newebe et fournit les données au client via des webservices REST.
* La base de données gère les données et la réplication.

## Client

La partie client se base sur un mode MVC local :

* Le modèle permet de manipuler les données localement et de transmettre les actions effectuées au serveur.
* La vue construit les widgets et les positionne.
* Le contrôleur décide des actions à entreprendre en fonction des événements produits.

### Organisation des modules

Un module principale permet de gérer le compte utilisateur et d'accéder aux autres application via un menu situé en haut de la page. Lorsqu'un page d'un onglet à un autre, si la page n'a pas été chargée, elle est rappatriée depuis le serveur. Si elle est déjà chargée elle est simplement affiché tandis que la page précédente est masquée.
Chaque page d'application est gérée par un module spécifique. 

## Serveur

## Base de données 
