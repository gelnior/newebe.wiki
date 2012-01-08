## Overview

* Client is in the browser.
* Asynchronous web server handles request from client and communicate with contact newebes.
* Server actions are available through REST web services.
* Communications between Newebe nodes are also based on REST principles.
* A document database stores the data.
* Every data is represented by a document. Newebes communicates each other by sending documents directly
to each other.

## Client

Client side architecture is based on Backbone JS framework :

* Models allow to handle data locally. 
* Model could have a view linked to it to display any instance of it efficiently in the UI.
* A view for the whole application manages widgets, models and database interactions.
* a router makes the app to have the right behavior when a route is written in the hashpart of the URL.

### Modules

Every application of Newebe has a separate code and can be considered as a module. 

* Platform: A module wrapping all other allowing to browse applications via a menu.
* Profile: handles profile data.
* Contact: to manage contacts.
* News: to publish microposts.
* Pictures: to publish pictures.
* Notes: to write personal notes.
* Activities: To display activities from newebe owner and its contacts. Allow to launch synchronization process.

## Server

Server is a set of webservices that can be triggered via HTTP requests.

### Client requests
 
This how client calls are processed : 

* Checks authentication through a cookie if needed.
* Check if sent data are corrects.
* If everything is OK, requested data are sent as response.
* When something is created or modified (micropost posting, profile edition...), data are sent to trusted contacts.

### HTML Pages

To facilitate view building, server serves HTML pages for each application that just contains the layout. Data are filled via client code. So pages are rendered in two times, layout rendering from server template and data displaying through client.

### Newebe communications

Server sends requests to contacts and handles requests from contacts. When a request is received, it checks if contact key is listed in the trusted contact list then it handles it.

## Database

Database is handled by CouchdDB. It is a document database (NoSQL) that stores data as document (JSON objects). It is schema free. Each table is built with two javascripts function. 

Couchdbkit a python library, allows to access to DB like with an ORM. 

Newebe uses both Couchd and Couchdbkit in a very simple way, but I could write a lot about Couchdb and Couchdbkit so I prefer to give you the link to their documentation. 

* [[Livre Couchdb|http://guide.couchdb.org/]] 
* [[Aide Couchdbkit Django|http://couchdbkit.org/docs/django-extension.html]]

