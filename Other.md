Posté par Larry Cow le 18/01/12 à 12:06. Évalué à 6.

Bel effort. Tu as des pistes en termes d'interopérabilité? Je prêche pour ma paroisse (forcément), mais as-tu notamment regardé du côté de Zot! (le - nouveau - protocole sous Friendica, qui se veut le plus agnostique possible) ?

Je ne parlerais pas d'interconnexion avec Diaspora, vu que j'ai cru comprendre que c'était un bordel sans nom ;)
Répondre
Ce commentaire est-il
ou
?

    [^] [-] # Re: Interop'

    Posté par gelnior (page perso) le 18/01/12 à 13:59. Évalué à 1.

    Tout d'abord merci. Je ne me suis pas encore penché sur le problème de l'interopérabilité bien que toutes les données d'un newebe soient accessibles par des URI (RESTful). Pour ce qui est de Zot! je ne connaissais pas. Je vais suivre son avancement avec attention car effectivement cela a l'air intéressant.
    Répondre
    [^] [-] # Re: Interop'

    Posté par Dorian (page perso) le 18/01/12 à 14:11. Évalué à 4.

    Diaspora utilise des standards :
        Webfinger (Identité de chaque personne)
        Salmon (Partage vers les autres serveurs avec la sécurité d'identité des serveurs)
        PubSubHubHub (du PUSH mais via le web)
        ActivityStream (RSS mais pour une personne)
        OAuth (authentification)

    Diaspora ne supporte pas encore totalement OStatus car OStatus ne permet pas d'avoir des publications privées.

### Links

https://docs.google.com/document/pub?id=1NWZ9xhsQvUL24IDa4erYcEZwkoNH6m13fizn8_og0gY