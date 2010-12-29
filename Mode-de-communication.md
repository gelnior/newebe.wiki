### Fonctionnement

* Lorsqu'un newebe effectue une opération il la transmet à tout ses contacts autorisés : newebe génère une requête par contact.
* Si le newebe voisin ne répond pas : réessai 3 fois (nombre paramétrable).
* S'il ne répond toujours pas l'envoi de l'information à ce newebe est annulé.
* Un newebe qui démarre demande à tout ses contacts les informations publiées depuis sa dernière requête (synchronisation).
* Un newebe vérifie sa synchronisation avec les autres newebe périodiquement (toutes les 24h par exemple).
* Un newebe peut refaire une synchronisation avec n'importequel newebe depuis une date donnée. 

### Requête transmise

* Author Key : Clé publique identitiant l'auteur du document.
* Request Date : Date indiquant le moment où la requête est transmise.
* Documents : La liste des documents transmis.

Un document suit le format suivant : 

* Author : C'est l'auteur du contenu transmis
* Creation Date : date de création du document
* Type : C'est le type du document.
* Data preview : Une version affichable en petit du document.
* Attachments : Permet d'attacher un document à ce document (profondeur maximale 1)
* Verb : Introduit une notion d'action de l'auteur sur le contenu transmis.

Les requêtes sont envoyées au format JSON.

**Exemple**

    {
     "requestDate": "2010-12-12 10:15:12",
     "documents" : [
        {
          "author": "gelnior",         
          "authorKey": "23I32NK4N324K2341",
          "creationDate": "2010-12-12 10:10:12",
          "relativeURI": "/news/micro-post/1335"/
          "type": "micropost",
          "dataPreview": "Super journée !",
          "text": "Super journée !",
          "attachments": [],
          "verb": "write",
        },
        {
          "author": "gelnior",
          "authorKey": "23I32NK4N324K2341",
          "creationDate": "2010-12-12 09:10:12",
          "type": "news",
          "relativeURI": "/news/news/244"/
          "title": "Tutorial SheevaPlug",
          "dataPreview": "Tutorial SheevaPlug ; Bla bla...",
          "text": "Bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla",
          "attachments": [],
          "verb": "write",
        },
      ]
    }

### Déclenchement

Couchdb permet de surveiller tous les changements opérés dans la base de données. Lorsqu'une nouveauté survient, si le type de donnée incriminée nécessite une synchronisation, Newebe génère un document Couch décrivant l'activité réalisé (ex: { date: "25/12/2010" author: Gelnior verb: posted type: micropost id: 3434324 }). Un thread est généré par objet modifié et par contact. Chaque thread effectue les opérations suivantes :

* Essaye 3 fois d'envoyer une requête au contact impliqué.
* Si l'action a échoué, il crée un document lié à la requête indiquant que l'envoi à ce contact n'a pas fonctionné.
* Si l'action a réussi, il crée un document lié à la requête indiquant que l'envoi à ce contact a bien fonctionné.

### Synchronisation

Lorsqu'une synchronisation s'opère, des envois par paquets de 20 documents sont réalisés. Les documents décrivant les requêtes sont mis à jour.