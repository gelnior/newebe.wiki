**Doit-on utiliser un protocole de communication existant ?**

Gelnior : Je n'ai rien trouvé de convainquant pour le moment... Je crois que je vais réinventer la roue....

**Si oui, quel protocole de communication utiliser ?**

cf. dessus

**Comment intégrer les bib javascript tierce proprement dans le projet (actuellement elles sont commitées directement dans le projet) ?**

Gelnior : Etant donnée le peu de bib externes utilisées pour le moment ceci n'est plus considéré comme un problème.

**Vaut-il mieux réaliser des "couchapps" ou avoir un intermédiaire comme Django ?**

Gelnior : Bien que les couchapps semblent être très intéressantes et pouvoir faciliter le déploiement de nouvelles applications, je penche pour une solution django + couchdb. Cela me semble plus sain de séparer clairement le client, la serveur web et la base de données, quite à avoir des redondances.