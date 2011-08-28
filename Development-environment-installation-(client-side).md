Client side is written in Coffeescript, a language that need to be converted to javascript to work well. This need a compilation time. Compilation is handled via a kind of makefile called Cakefile. It needs a software called cake to run. So Coffeescript compiler and Cake are both needed. Moreover we are going to use two more tools: stylus to write CSS in an easier way and Uglifyjs to optimize produced javascript. All these tools needs node.js to run. 

**Installation Coffee Script**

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

**Installation Stylus**

Stylus permet de générer les fichiers CSS, il est nécessaire de l'installer pour travailler sur les feuilles de styles.

     npm install stylus

###Utilisation###

Une fois Coffee-script installé, vous pouvez modifier les sources. Pour que vous modifications s'appliquent, il suffit de lancer le script de build (le Cakefile) par la commande suivante depuis le répertoire du module concerné :

    cake build 

Pour que le build se lance automatiquement après chaque modification des sources, il faut invoquer la commande :

    cake watch

Pour convertir un fichier .styl en .css il faut appeler stylus sur ce fichier, par exemple :

stylus styles/activities.styl

Ressources

Doc Coffee Script

Aide Cake
