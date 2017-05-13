# Champs obligatoires CAHIER

Présentation des champs obligatoires pour CAHIER en ordre de priorité, sur lesquels peut se fonder la navigation dans le catalogue.

[TOC]

## Adresse(s) Internet de référence (URL) 0-n

dc:identifier\[@xsi:type\]
/TEI/teiHeader/fileDesc/publicationStmt/idno\[@type\]

* Si pas d’adresse, le texte apparaît dans le catalogue pour les humains, mais la notice n’est pas envoyée aux moissonneurs.
* Si une adresse, alors il faudrait que ce soit le texte intégral html, notamment pour qu’un moissonneur puisse pondérer la notice avec le texte
* Si plus d’une adresse, après le texte intégral en html, donner un lien vers le texte dans d’autres formats, notamment la source XML/TEI ou une version texte brut pour la recherche. Le type-mime du lien peut être précisé dans dc:identifier/@xsl:type et idno/@type (séparateur '-' au lieu de '/', pour respecter la contrainte de contenu, QName).

## Titre(s) 1-n

dc:title\[@xml:lang\]
/TEI/teiHeader/fileDesc/titleStmt/title\[@xml:lang\]\[@type='|main|sub'\]

Le titre est obligatoire, l’éditeur doit fournir un titre forgé si nécessaire.
Pour un titre en plusieurs langues, la notice Dublin Core générée à partir du document XML/TEI comportera autant de titres que de langues.
En cas de titres complexes dans le TEI (sous-titre, sur-titre…), un titre composite est composé dans la notice, pour chaque langue, selon l’ordre des “title” qui ne portent pas d’attribut @type, ou des attributs @type="main" et @type="sub".

## Auteurs et contributeurs 0-n

dc:creator
/TEI/teiHeader/fileDesc/titleStmt/author\[@key\]
/TEI/teiHeader/fileDesc/titleStmt/principal\[@key\]
dc:contributor
/TEI/teiHeader/fileDesc/titleStmt/editor\[@key\]

Les auteurs sont identifiés dans le document XML/TEI par un attribut @key, contenant la forme d’autorité fournie par [IdRef SUDOC](http://www.idref.fr).
À chaque nom correspond un champ de la notice OAI-Dublin Core.
Pour l’application publique, les auteurs sont une information importante de la ligne bibliographique, mais comme clé de regroupement, ils seraient redondant avec la division des corpus.

## Dates

dc:date, dcterms:created (date primaire, de création, jugée la plus pertinente par l’éditeur pour placer la ressource dans une chronologie)
/TEI/teiHeader/profileDesc/creation/date\[@when\] 
(date secondaire, par exemple date d’édition d’un texte ancien, non sorti en OAI, uniquement pour CAHIER)
/TEI/teiHeader/fileDesc/sourceDesc/biblFull|bibl//date\[1\] 
dcterms:issued (date de l’édition électronique, surtout pour les mises à jour et l’annonce des nouveautés)
/TEI/teiHeader/fileDesc/editionStmt/edition/date

Dans le contexte d’un corpus, une simple date n’est souvent pas suffisante. Il faut pouvoir signifier une période. Ceci s’indique en TEI avec les attributs @notAfter, @notBefore. Dans certains contextes, comme le catalogue CAHIER et les autres moissonneurs, il faut pouvoir choisir une date “point” dans le segment. Cette date point doit être un choix de l’éditeur, à signifier par l’attribut @when. Si les attributs @notAfter et @notBefore sont présents, il est entendu que cette date @when est une conjecture.

La date significative dans un segment ne peut être choisie automatiquement. Il y a au moins trois cas. Pour les imprimés, la date de fin est la date de publication du vivant de l’auteur, la date de début peut être nécessaire pour refléter le contexte historique de la période de composition, ou de première publication d’un article ou d’un poème lorsqu’il s’agit d’une compilation. Mais la date importante est la date de fin. Pour un manuscrit d’auteur, la date importante peut être au contraire la date de début (tandis que la date de fin est celle de publication lorsqu’il y a lieu). Pour les incertitudes sur un texte médiéval, la convention est de choisir la date de milieu. 

## Langue(s)

dc:language
/TEI/teiHeader/profileDesc/langUsage/language\[@ident\]\[@usage\]

Le catalogue CAHIER présentera un set de textes français, et un pour les autres langues.

## Type 

On propose l’idée de réunir des [types] de textes (ou de documents encodés) pour répondre à une demande de la recherche (exemple : encodage de manuscrit). 

Liste de termes à réfléchir, et attendue par Isidore.

