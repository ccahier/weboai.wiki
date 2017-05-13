
Weboai est un agrégateur “intermédiaire”, c’est à dire qu’il agrège les notices d’une communauté de “fournisseurs” (ordre du millier) pour les faire connaître auprès des moissonneurs généralistes (ordre du million). Entre les deux, l’application propose un catalogue public permettant de faire connaître les ressources produites par la communauté. Cette éditorialisation du catalogue de la communauté confronte les pratiques documentaires et force les partenaires à converger sur l’interprétation des champs et les vocabulaires, au bénéfice de la qualité des notices pour les moissonneurs.

## Alimentation

L’alimentation se fera prioritairement sur les fichiers source (XML/TEI-P5), déclarés par un ou plusieurs [Sitemaps](http://www.sitemaps.org/) (un protocole XML déclaratif utilisé par les moteurs de recherche). Chaque entrée pointera vers un fichier XML/TEI que le catalogue chargera pour en extraire la notice.

Si des sources TEI-P5 ne peuvent pas être disponibles en ligne, le partenaire doit avoir son entrepôt OAI.

## Façade publique

Il a été décidé que l’intérêt principal de l’application est l’exposition de différents corpus, c’est l’accès principal. Derrière les corpus il y a des partenaires, la synthèse des flux de nouvelles pour les partenaires est hors du périmètre de Weboai car d’autre applications sont plus appropriées pour ce besoin. A un corpus est associé un flux de nouvelles (RSS), en partie généré par les événements dans les notices (ajouts, nouvelles éditions). Ces corpus constituent autant de *Sets* dans le flux OAI, avec des métadonnées Dublin Core, que les moissonneurs exploitent pour identifier les sources.

Les fonctionnalités de la façade publique dépendent fondamentalement des champs d’informations que l’on peut garantir chez les partenaires.