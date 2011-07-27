# Installation de l'environnement de développement pour le client

Coffee Script est le langage utilisé par la partie client pour fonctionner. Pour que les changements opérés s'appliquent il faut passer par une phase de compilation. La compilation est assurée par le logiciel Cake. Celui est compris dans le pack Coffee Script.

L'environnement node.js étant optimisé pour le développement javascript propose de nombreux outils qui nous seront utiles (notamment un compilateur coffeescript, un builder et un compilateur stylus). Pour travailler sur Newebe côté client Node.js est donc nécessaire.

### Installation Coffee Script

Tout d'abord installer git :

    apt-get install git-core

Pour utiliser coffee script, il faut tout d'abord installer node.js :

     git clone https://github.com/ry/node.git﻿

     cd node
     ./configure
     make
     make install

Ensuite installer le gestionnaire de packet node, npm :

    curl http://npmjs.org/install.sh | sh

Pour enfin installer coffe-script :

    npm install coffe-script

Cake, l'outil gérant la compilation :

    npm install cake

et Uglifyjs le minifier de code javascript :

    npm install uglify-js

### Installation Stylus

Stylus permet de générer les fichiers CSS, il est nécessaire de l'installer pour travailler sur les feuilles de styles.

    npm install stylus

### Utilisation

Une fois Coffee-script installé, vous pouvez modifier les sources. Pour que vous modifications s'appliquent, il suffit de lancer le script de build (le Cakefile) par la commande suivante depuis le répertoire du module concerné :

    cake build 

Pour que le build se lance automatiquement après chaque modification des sources, il faut invoquer la commande :
 
    cake watch

Pour convertir un fichier .styl en .css il faut appeler stylus sur ce fichier, par exemple :

    stylus styles/activities.styl

### Ressources

[[Doc Coffee Script|http://jashkenas.github.com/coffee-script/]]

[[Aide Cake|https://github.com/jashkenas/coffee-script/wiki/%5BHowTo%5D-Compiling-and-Setting-Up-Build-Tools]]