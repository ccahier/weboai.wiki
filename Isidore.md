# Questions à Stéphane Pouyllau sur [Isidore](http://www.rechercheisidore.fr/)

[TOC]

## La relation éditoriale entre Isidore et les corpus. 

* Signalement de ressource
* Enrichissement des métadonnées pour relier les ressources entre elles
* Accès au web profond (caché derrière des bases de ressources)

## Les doublons ?

Plusieurs organisations ont, ou vont avoir, un serveur OAI pour leurs collections, dont une part ne concerne pas CAHIER. Isidore moissonnera l’entrepôt du partenaire, ainsi que celui de CAHIER, est-ce que cela ne risque pas de créer des doublons ?

Si le dc:identifier est le même (même adresse Internet), alors les notices sont fusionnées, c’est à dire qu’on ne trouve pas deux résultats pour la même adresse. Les notices sont aussi fusionnées lorsqu’elles partagent les mêmes titres, auteurs, producteurs. Donc, si la même notice paraît dans l’entrepôt OAI d’un partenaire, et dans celui de CAHIER, il n’y a pas de risque de doublons. Des réglages plus fins sur les *Sets* permettent de contrôler sous qui apparaîtront les notices. 

(à vérifier, la même ressource-adresse peut-elle apparaître sous CAHIER et sous le partenaire, sans créer des doublons dans les résultats de recherche ?)

## Est-ce que Isidore est intéressé par le moissonnage de TEI ? 

Le protocole OAI autorise plusieurs formats pour les notices (en plus de Dublin Core, MODS, MARCXML…). Isidore s’intéresse à TEI, aussi bien pour le teiHeader comme forme de notice dans un emballage OAI, ou bien comme format d’accès au texte intégral.

## Quelle est la bonne taille pour un “texte” ?

La granularité est une décision scientifique. Il faut se souvenir que Isidore n’est pas le moteur de recherche d’un corpus mais un collecteur de notices, destinées à rapprocher les ressources entre elles. Pour les corpus sériels (lettres, pièces d’archives, catalogue bibliographique…), il est parfois pertinent de proposer des notices pour des séries éditorialisées (ex : un volume de correspondance édité, un carton d’archive…).

## Isidore accepte-t-il des notices sur des textes qui ne sont pas encore disponibles sur le Web à une adresse pérenne ?

Isidore favorise avant tout les ressources accessibles en texte intégral.

## Comment fonctionne les facettes ISIDORE du volet de gauche ?

* organisation : Pour chaque entrepôt OAI, Isidore lit les métadonnées de l’entrepôt, ainsi que celui des “Sets”.
* catégorie, discipline : le classement d’une ressource dans ces deux thesaurus est obtenue par un catégoriseur automatique sur le texte intégral
* La période historique résulte d’un calcul entre le champ dc:coverage et le titre de la ressource. 

## Indexation sujet, référentiels

Pour l’indexation générale, Isidore préfère le bruit (Rameau) au silence, mais pour des domaines disciplinaires, Isidore est très intéressé par toutes les listes de termes validées par une communauté universitaire.  

Idée de listes d’autorité pour les sources littéraires

* Type de ressource (dc:type) : manuscrits, images, textes (?), correspondance, …?
* Période historique ?

## Comment signaler qu’un texte est disponible en plusieurs formats ?

Proposer plusieurs adresses de référence, un dc:idenfier pour chaque format, et notamment le TEI.