

Les fonctionnalités de Weboai correspond globalement aux fonctionnalités d’un <i>OPAC</i> (<i>Online Public Access Catalog</i>), une interface de consultation en ligne, une extension OAI, et des filtres spécifiques d’importation et d’exportation. Ces fonctionnalités sont aussi implémentées dans un logiciel de bibliothèque numérique.



[TOC]

## Bibliothèques numériques

Parmi les logiciels de bibliothèque numérique les plus <a href="http://www.bibliopedia.fr/index.php/Solutions_logicielles_pour_biblioth%C3%A8ques_num%C3%A9riques">réputés en France</a>, nous aborderons&nbsp;: Greenstone,  Omeka, EPrints, et XTF. CAHIER n’est pas concerné par la publication des documents eux-mêmes, qui restent hébergés chez le partenaire, ces applications sont analysées pour leurs fonctionnalités de navigation et de recherche dans les notices. Une attention précise sera prêtée à l’architecture logicielle afin que le choix profite à l’écologie applicative du consortium CAHIER.

### <a href="http://www.greenstone.org/">Greenstone</a>

<a href="http://www.greenstone.org/">Greenstone</a> est un logiciel de bibliothèque numérique réputé chez les bibliothécaires. Il fonctionne comme un explorateur de dossiers avec des métadonnées. La version 2 est en Perl et C++, la version 3 en développement sera en Java mais conserve des librairies C (accès natif JNI). Les notices ne sont pas produites avec l’outil mais importent le format MARC (les bibliothécaires ayant généralement un SIGB pour les produire). Cette architecture ancienne demande à investir dans du développement Perl.

### <a href="http://omeka.org">Omeka</a>

<a href="http://omeka.org">Omeka</a> est un logiciel de bibliothèque numérique PHP-MySQL. Le produit se présente comme fondé sur le modèle documentaire du Dublin Core simple (les 15 éléments, insuffisants pour CAHIER). La possibilité de définir un <a href="http://omeka.org/codex/Creating_an_Element_Set">autre modèle documentaire est prévue</a>. Des partenaires CAHIER utilisent Omeka. Leur opinion est requise avant d’engager le consortium avec cette solution pour la publication des notices (mais pas des textes).

### <a href="http://www.eprints.org/ ">EPrints</a>

<a href="http://www.eprints.org/ ">EPrints</a> est un logiciel de bibliothèque numérique Perl-MySQL surtout orienté vers les collections de fichiers binaires (images, sons, mais aussi pdf). Le périmètre des fonctionnalités correspond bien au besoin du catalogue OAI Cahier&nbsp;; on remarque par exemple un outil de production de notices avec suggestion de termes depuis des listes d’autorité, un fichier de configuration du schéma des notices, ou un contrôle de la présentation des citations bibliographiques pour les résultats de recherche. Le fournisseur OAI a été récemment révisé pour se conformer au protocole sur les <i>resumption tokens</i>. Cette perspective est séduisante, mais elle souffre d’un gros inconvénient&nbsp;: l’architecture logicielle est ancienne (plus de 10 ans), il ne semble pas judicieux d’investir du développement dans cet environnement.

### <a href="http://xtf.cdlib.org/">XTF</a>

<a href="http://xtf.cdlib.org/">XTF</a> est un logiciel de bibliothèque numérique JAVA-XSLT2-Lucene apprécié pour son support de TEI avec un fournisseur OAI. L’outil peut être étendu et configuré par la personnalisation d’XSLT(2), compétence répandue dans CAHIER. La recherche dans le catalogue n’est pas strictement séparée de la recherche plein texte dans les documents, ce qui demanderait à intervenir au cœur de l’architecture du logiciel. Enfin, XTF se concentre sur la diffusion et ne présente aucun outil de production et de correction de notices.

## Bases documentaires

Les fonctionnalités nécessaires au catalogue OAI CAHIER sont aussi disponibles dans un SIGB (Système Intégré de Gestion de Bibliothèque) par exemple le logiciel libre <a href="http://www.koha.org/">Koha</a>, mais aussi <a href="http://www.pmbservices.fr/nouveau_site/pmbservices.html">PMB</a> ou <a href="http://umramap.cirad.fr/amap2/logiciels_amap/index.php?page=openamaptheque">OpenAmapthèque</a>. Cependant, ces produits intègrent d’autres services nécessaires dans le contexte d’une bibliothèque&nbsp;: gestion des acquisitions, du budget, des lecteurs, des prêts, des périodiques… Ces systèmes sont complexes, leur paramétrage est un métier à part entière qui nécessite des entreprises commerciales, et surtout, ils sont centrés et limités aux notices de format MARC. Ces outils ne peuvent pas être retenus pour CAHIER, mais l’expertise des bibliothèques reste la référence pour ce projet. Aussi seront analysées des applications documentaires centrées sur la gestion de notices en XML.

### <a href="http://notix.org">Notix</a>

<a href="http://notix.org">Notix</a> est un logiciel documentaire libre commandé par le ministère de l’Équipement pour remplacer une suite commerciale de l’éditeur Ever (Java-Oracle). Notix a été développé initialement par Frédéric Glorieux avec la société AJLSM. Notix comporte toutes les fonctionnalités d’un SIGB qui intéressent le catalogue OAI CAHIER, et uniquement celles-ci (rien par exemple pour les exemplaires ou les prêts). On déconseillera cependant l’architecture logicielle, obsolète et peu stable (Java-Cocoon-SDX-Exist), par contre des concepts restent pertinents, notamment un moteur de formulaires configurable pour produire des notices XML.

### <a href="http://www.ori-oai.org/">ORI-OAI</a>

<a href="http://www.ori-oai.org/">ORI-OAI</a> permet de constituer des portails documentaires exposant des ressources pédagogiques pour la consultation publique et le protocole OAI-PMH. Les modules applicatifs indépendants définissent les fonctionnalités précises&nbsp;: circuits de référencement (<i>workflow</i>) et formulaires de saisie, indexation et recherche, fournisseur OAI-PMH. La solution de formulaire choisie est <a href="http://www.orbeon.com/">Orbeon</a>, un très gros <i>framework</i> immité de Cocoon, dont le système de flux XML (<i>pipelines</i>) est complexe et gourmand en ressources. La recherche et l’indexation s’effectue avec <a href="http://lucene.apache.org/core/">lucene</a>, une excellente librairie Java ma^trisée par l’équipe de développement, mais qui n’est pas requise pour la volumétrie attendue. Le fournisseur OAI intégré est <a href="http://www.oclc.org/research/activities/oaicat.html">OCLC OAICAT</a>, utilisé aussi par la BNF. Cette solution JAVA agrège de nombreux composants, parfois très lourds, si bien qu’il vaut mieux adopter les composants plutôt que l’ensemble. 

### <a href="https://sourceforge.net/projects/xtogen/">XToGen</a>

<a href="https://sourceforge.net/projects/xtogen/">XToGen</a> est une solution logicielle libre de formulaires XML en PHP, sans dépendance à un <i>framework</i>, orienté vers les notices documentaires. Le projet était initialement en <a href="http://xtogen.tech.fr/fr/index.html">JAVA</a>, avec une expérience d’une dizaine d’années pour de nombreux projets avec des institutions patrimoniales ou des laboratoires SHS. L’expertise a été dernièrement portée en PHP pour quelques projets spécifiques. L’école des chartes et l’IRHT ont financé l’exposition publique des sources sur une forge afin de pouvoir utiliser le produit pour leurs projets. La base de code est simple, elle peut être modifiée sans aucune dépendance à la société commerciale qui a initié le projet.

## Conclusion

En conclusion, l’état de l’art précise le périmètre des fonctionnalités, mais aucune solution complète ne peut être adoptée sans réserve. 
