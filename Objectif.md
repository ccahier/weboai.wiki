# Objectif

Valoriser les corpus d’auteurs numériques des partenaires CAHIER :

* sur le portail du consortium ;
* en déclarant les ressources XML/TEI aux principaux moissonneurs OAI.

Weboai est un agrégateur « intermédiaire » : il agrège les notices de la communauté CAHIER pour les déclarer ensuite aux moissonneurs généralistes.

Une difficulté : l’hérérogénéité des pratiques d’encodage des métadonnées.
Weboai est donc :

* un logiciel libre qui implémente un entrepôt OAI et propose une interface de validation et d’alimentation des notices ;
* une initiative communautaire pour faire converger les pratiques d’encodage des métadonnées.

# Méthode

* Échanges continus avec les membres du consortium de manière à dégager un schéma commun de teiHeader.
* Ce schéma définit uniquement le jeu de métadonnées indispensables à la production des notices OAI (TEI → DC).
* Implémentation de la spécification pour la transformation et la publication des notices.


Solutions techniques

* Relax-NG et Schématron pour les schéma et la validation ;
* Sitemaps / XML pour la déclaration des corpus et l’alimentation automatique de la base ;
* XSLT pour la transformation des teiHeader en notices OAI / Dublin Core.
* SQLite pour la base de données ;
* PHP comme langage web (notamment pour l’implémentation d’un entrepôt OAI).
