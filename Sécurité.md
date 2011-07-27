Gelnior : Mes connaissances dans le domaine étant limitées ainsi que mon intérêt pour ce genre de problématiques, je m'en remets à une bonne âme qui voudrait bien me conseiller, voire mieux qui contribuerait au code pour les questions de sécurité. 

N'hésitez pas à remplir cette section pour toute proposition !


## Mot de passe

Le mot de passe du propriétaire est enregistré en SHA-224.

Lorsqu'un utilisateur s'authentifie, le mot de passe transmis est converti en SHA-224 et comparé à la chaîne enregistrée.

## Configuration base de données TODO
 
Penser à sécuriser la base de données avec une configuration spécifique notamment positionner un mot de passe et ne permettre qu'à l'IP 127.0.0.1 d'accéder à CouchDB.

## FOAF + SSL TODO

description : http://www.w3.org/wiki/Foaf%2Bssl

Ce mode d'authentification entre deux noeuds semble bien coller au mode de communication des Newebes. J'aimerai donc implémenter quelque chose de proche.