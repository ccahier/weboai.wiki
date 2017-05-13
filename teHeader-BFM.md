# Base de français médiéval (ENS Lyon, ICAR) descripteurs documentaires pour OAI (via TEI)


[TOC]

La <a href="http://bfm.ens-lyon.fr/">base de français médiéval</a> comporte plus d’une centaines de textes médiévaux en TEI. Les métadonnées sont stockées dans une base de données qui exporte les descripteurs au “format” &lt;teiHeader&gt;. Le <a href="http://ccfm.ens-lyon.fr/IMG/pdf/Manuel_Descripteurs_BFM.pdf">Manuel de description des textes pour la BFM</a> témoigne d’une réflexion documentaire très avancée couvrant largement plus que les nécessités OAI. Le modèle, confronté à des écrits médiévaux, a établi des concepts et des distinctions qui méritent une diffusion plus large.

Selon la terminologie du manuel, une notice interchangeable s’intéresse avant tout à l’*œuvre*, et non à l’édition ou au manuscrit. Nous parlerons ici de *texte*, notion plus vague que *œuvre*, mais qui préjuge moins du genre textuel (est-ce qu’une charte est une *œuvre* ? Surtout pour les textes plus récents, le terme œuvre qualifie plus souvent la littérature, opposée par exemple à la presse).

Les précisions à demander au modèle BFM sont présentées ici en ordre de priorité, elles concernent généralement (mais pas seulement) les descripteurs décrits dans la section « 2. Description générale de l’œuvre » du manuel de description.

## URI identifiante ? &lt;dc:identifier&gt;

Le protocole OAI requiert que chaque ressource soit identifiée par une URI qui réponde. Le lieu TEI le plus pertinent pour cette information est fileDesc/publicationStmt/idno (le premier). Un éditeur numérique trouvera avantage a entretenir des URIs pérennes pour ses textes (et non seulement les notices), quelles que soient les technologies. Un schéma d’adressage prévisible a montré des avantages, par exemple pour accéder à une même ressource en différents formats. Ex : http://editeur.org/corpus/livre (page d’accueil du corpus pour navigateur) déclinable selon plusieurs extensions pour différents format, ex :  http://editeur.org/corpus/livre .(xml|epub|html|txt…); xml : source XML/TEI ; epub : export pour liseuse…

## Auteur, &lt;dc:creator&gt;

Est-ce que la base conserve pour les auteur une forme standardisée “triable” : Nom, Prénom (naissance-mort) ? Elle serait souhaitable dans un export TEI en teiHeader/fileDesc/titleStmt/author/@key

## URI de licence, &lt;dc:rights&gt;

L’information de licence à communiquer est surtout une URI (obligatoire pour Europeana), d’autant plus s’il s’agit d’un type de licence connu (par exemple Creative Commons). Cela permet à une application d’interpréter automatiquement les droits attachés à une ressource, afin par exemple de pouvoir filtrer des résultats entre les textes qui sont téléchargeables ou seulement communicables. Le détenteur des droits est à préciser dans &lt;dc:publisher&gt;.

teiHeader/fileDesc/publicationStmt/availability/licence/@target

## Éditeur, &lt;dc:publisher&gt;

Dans le cadre de CAHIER, l’éditeur est un champ qui sera attribué par héritage, pour l’inter-opérabilité des fichiers TEI, il pourrait être utile de normaliser une valeur dans teiHeader/fileDesc/publicationStmt/publisher

## Sujets

La BFM a engagé une réflexion sur d’autres descripteurs, notamment le lieu (région dialectale), spécialement bien placé dans teiHeader/profileDesc/region. La liste d’autorité des types de texte pourrait concerner les autres partenaires CAHIER (à valider). Est-ce que le laboratoire ICAR maintient d’autres corpus ?

## Modèle de &lt;teiHeader&gt;

~~~~~~
:::xml
<?xml version="1.0" encoding="UTF-8"?>
<!--
Exemple de <teiHeader> de la BFM,
avec discussion des points de convergence dans la communauté CAHIER,
sans affecter en aucun cas la richesse des spécificités du projet.

[AL] Alexei Lavrentev
[FG] Frédéric Glorieux
[SH] Serge Heiden
[VJ] Vincent Jolivet
-->
<teiHeader type="text" xml:lang="fr">
  <fileDesc>
    <titleStmt>
<!-- 
[FG] Est-ce possible d’utiliser au moins @type="main" pour le titre principal ?
La documentation TEI propose plusieurs valeurs pour l’attribut @type
http://www.tei-c.org/release/doc/tei-p5-doc/fr/html/ref-title.html
Ceci permet à un consommateur d’éviter les valeurs spécifiques au projet, 
sans pour autant empêcher des titrailles complexes (ex : titre et sous-titre
traduits).

[AL] Oui, il suffit de remplacer "normal" par "main".

-->
      <title type="normal">Diz et proverbes des sages</title>
      <title n="1" type="formal">dizsages</title>
      <title type="reference">dizsages</title>
      <title type="DEAF">DizSagesM*</title>
      <title type="gmd">transcription électronique</title>
<!--
[FG] Est-ce que la base conserve une forme normalisée pour l’auteur,
selon une forme de type “Nom, Prénom (naissance-mort)” ? (NF Z 44-061)
<author key="Baudelaire, Charles (1821-1867)">Charles Baudelaire</author>

[AL] Non, on n'a pas pensé à normaliser les auteurs médiévaux, mais je suis 
d'accord qu'il faut qu'on le fasse. Nous allons embaucher un vacataire 
pour chercher les formes d'autorité dans le catalogue de la BnF... (la
distinction nom/prénom et les dates de vie sont souvent pas évident pour
ces auteurs, sans parler de toutes les variantes graphiques).
Pour les oeuvres anonymes, il faudrait simplement ne pas exporter le champ
"auteur".
-->
      <author xml:id="anonyme">anonyme</author>
<!--
[FG] Cette valeur peut-elle être exportée comme <dc:contributor> ?
[AL] Oui, je crois
-->
      <editor role="editor">Équipe diachronie et bases textuelles d'ancien et moyen français 
- ENS de Lyon / UMR 5191 ICAR</editor>
    </titleStmt>
    <editionStmt>
      <edition>transcription électronique</edition>
      <respStmt xml:id="encoder4">
        <resp>adaptation du balisage aux normes BFM TEI P5</resp>
        <name xml:id="AL">Alexei Lavrentiev</name>
      </respStmt>
      <respStmt xml:id="proofreader2">
        <resp>deuxième relecture et vérification du balisage</resp>
        <name xml:id="BS">Bérénice Stoll</name>
      </respStmt>
      <respStmt xml:id="digitizer2">
        <resp>océrisation</resp>
        <name xml:id="KM">Khadija Mahfoud</name>
      </respStmt>
      <respStmt xml:id="proofreader1">
        <resp>première relecture</resp>
        <name xml:id="SL">Sofia Lodén</name>
      </respStmt>
      <respStmt xml:id="encoder2">
        <resp>validation finale</resp>
        <name xml:id="VO">Vanessa Obry</name>
      </respStmt>
    </editionStmt>
    <extent>- Taille approximative du fichier encodé en TEI non compressé : 76759 octets
- Texte brut : 1109 lignes, 6506 occurrences-mots, 34708 caractères
(ces statistiques élémentaires ont été calculées avec l'outil Unix 'wc')
- Numéros de pages saisies : de 3 à 81 ;
- Nombre de mots d'après la base des descripteurs : <num xml:id="nb_mots_given">6636</num> ;
- Nombre de tokens (mots et ponctuations) d'après la base des descripteurs : <num xml:id="nb_tokens_given">7506</num>.</extent>
    <publicationStmt>
<!--
[FG] Est-ce possible d’inscrire ici une URI de référence pour la ressource ?
<idno>http://…</idno>

[AL] Nous sommes en train de définir les URL d'accès aux textes de la BFM
(https://groupes.renater.fr/wiki/txm-users/public/demande_de_fonctionnalites_du_portail/navigation). 
Même si cela ne sera implémenté que dans quelques mois, nous pourrons choisir 
une option et la mettre dans l'entête.
-->
<!--
[FG] Est-ce possible d’inscrire ici un terme standardisé qui est le <publisher>
du texte ?
La notion de <distributor> est difficile à pondérer dans un système d’information plus
large.

[AL] Oui, je pense qu'on peut simplement remplacer <distributor> par <publisher>

[FG] Très bien, en ce cas il vaut mieux ajouter une règle pour
publisher/[name|orgName]
Pour l'adresse, la documentation TEI propose plutôt
publicationStmt/address
mais cela présuppose qu’il n’y a qu’un éditeur avec une adresse,
ou alors il faut fonctionner en série (publisher, address)+
http://www.tei-c.org/release/doc/tei-p5-doc/fr/html/ref-publicationStmt.html

-->
      <distributor>
        <name>Projet BFM, ENS de Lyon / UMR 5191 ICAR</name>
        <address>
<addrLine>15, parvis René Descartes</addrLine>
<addrLine>69342 Lyon BP7000 Cedex 07</addrLine>
<addrLine>Tél : 04 37 37 63 10</addrLine>
<addrLine>Fax : 04 37 37 62 65</addrLine>
<addrLine>Mèl : bfm@ens-lyon.fr</addrLine>
<addrLine>http://bfm.ens-lyon.fr</addrLine>
</address>
      </distributor>
<!--
[FG] Serait-il possible d'indiquer l’URI de la licence ?
Par exemple de cette manière ?

<availability status="restricted">
    <licence target="
    http://creativecommons.org/licenses/by-nc-sa/3.0/fr/
    ">Texte expliquant la licence</licence>
</availability>

[AL] Oui. Il faut juste que je voie comment combiner le mieux <licence> avec mes <ab> 
typés, dont j'ai besoin pour générer les notices des textes... En fait, c'est 
<ab type="availability_file"> qui vise la licence CC, les autres concernent les CGU 
de la BFM et l'usage des fonctionnalités de TXM.

[FG] Je comprends, ce serait certainement très intéressant de normaliser ces droits.
Pour OAI, licence[1]/@target semble le plus robuste pour l’instant.

-->
      <availability status="free">
        <ab subtype="libre_1a" type="availability_bfm">
Les conditions générales de la Charte régissant les conditions 
d'accès et d'utilisation de la Base de Français Médiéval 
(http://txm.bfm-corpus.org/bfm/html/CGU.pdf), 
et notamment son Article 4 « PROPRIETE INTELLECTUELLE - DROIT 
D'AUTEUR », s'appliquent à tous les textes de la BFM. 
Les différentes formules de citation de la BFM sont 
proposées sur la page web suivante :
http://bfm.ens-lyon.fr/article.php3?id_article=281.
</ab>
        <ab type="availability_file">
          <hi>Conditions d'utilisation de ce fichier</hi> :
Ce fichier numérique est mis à disposition selon les termes 
de la licence Creative Commons Attribution - Pas d'Utilisation 
Commerciale - Partage à l'Identique 3.0 France 
(http://creativecommons.org/licenses/by-nc-sa/3.0/fr) avec une condition
supplémentaire d'offrir à la BFM toutes les modifications apportées.
Le projet BFM se réserve le droit d'intégrer ou non ces modifications
au sein de la BFM en citant leurs auteurs. Pour toute question relative
à l'usage de ce fichier ou pour proposer une modification, merci de
contacter :
<address>
<addrLine><name type="person">Céline Guillot</name></addrLine>
<addrLine>Mèl : bfm@ens-lyon.fr</addrLine></address>
        </ab>
        <ab subtype="illimité" type="availability_txmweb">
Condition d'accès par le portail BFM : 
Pas de limitation dans l'usage des fonctionnalités. Téléchargement autorisé.
</ab>
      </availability>
    </publicationStmt>
    <sourceDesc>
      <biblFull>
        <titleStmt>
          <title>Les Diz et proverbes des sages (Proverbes as philosophes)</title>
          <respStmt>
            <resp xml:id="editor">Éditeur scientifique</resp>
            <name type="person">Morawski, J.</name>
          </respStmt>
        </titleStmt>
        <extent>79 p. soit 3-16; 29-81</extent>
        <publicationStmt>
          <publisher>PUF</publisher>
          <pubPlace>Paris</pubPlace>
          <date>1924</date>
          <idno type="sigle_DEAF">DizSagesM*</idno>
          <idno type="cote_biblio">BIU : Mag-2.-067755</idno>
        </publicationStmt>
      </biblFull>
    </sourceDesc>
  </fileDesc>
  <encodingDesc>
    <projectDesc>
      <p>Projet : <name type="project">BFM - Base de Français Médiéval</name>
Resp. : <name type="person">Céline Guillot</name>
Équipe : Diachronie et bases textuelles d'ancien et de moyen français
Laboratoire : UMR 5191 ICAR
Institution : ENS de Lyon
<address>
<addrLine>15, parvis René Descartes</addrLine>
<addrLine>69342 Lyon BP7000 Cedex 07</addrLine>
<addrLine>Tél : 04 37 37 63 10</addrLine>
<addrLine>Fax : 04 37 37 62 65</addrLine>
<addrLine>Mèl : bfm@ens-lyon.fr</addrLine>
<addrLine>http://bfm.ens-lyon.fr</addrLine>
</address></p>
    </projectDesc>
    <editorialDecl>
      <p>Voir le <ref target="http://bfm.ens-lyon.fr/IMG/pdf/Manuel_Encodage_TEI.pdf"
>Manuel d'encodage XML-TEI de la BFM</ref> 
et les <ref target="http://bfm.ens-lyon.fr/IMG/pdf/Consignes_BFM.pdf"
>Consignes aux relecteurs de la BFM</ref>.</p>
    </editorialDecl>
    <tagsDecl>
      <namespace name="http://www.tei-c.org/ns/1.0">
        <tagUsage gi="num" occurs="1"/>
        <tagUsage gi="body" occurs="1"/>
        <tagUsage gi="front" occurs="1"/>
        <tagUsage gi="gap" occurs="1"/>
        <tagUsage gi="text" occurs="1"/>
        <tagUsage gi="foreign" occurs="1"/>
        <tagUsage gi="hi" occurs="2"/>
        <tagUsage gi="note" occurs="5"/>
        <tagUsage gi="corr" occurs="20"/>
        <tagUsage gi="choice" occurs="20"/>
        <tagUsage gi="sic" occurs="20"/>
        <tagUsage gi="w" occurs="29"/>
        <tagUsage gi="surplus" occurs="29"/>
        <tagUsage gi="supplied" occurs="33"/>
        <tagUsage gi="head" occurs="56"/>
        <tagUsage gi="pb" occurs="67"/>
        <tagUsage gi="ab" occurs="264"/>
        <tagUsage gi="div" occurs="266"/>
        <tagUsage gi="lb" occurs="1051"/>
      </namespace>
    </tagsDecl>
    <classDecl>
      <taxonomy xml:id="forme">
        <category xml:id="forme_vers">
          <catDesc>vers</catDesc>
        </category>
        <category xml:id="forme_prose">
          <catDesc>prose</catDesc>
        </category>
        <category xml:id="forme_mixte">
          <catDesc>mixte</catDesc>
        </category>
      </taxonomy>
    </classDecl>
  </encodingDesc>
  <profileDesc>
    <creation>
      <name type="author">anonyme</name>
      <title>Diz et proverbes des sages</title>
      <!--
[FG] Un export vers Dublin Core prendra en priorité les attributs
@notAfter et @notBefore de teiHeader/profileDesc/creation/date[1]

[AL] OK. L'ordre des différents types de date est stable, mais il serait plus sûr d'utiliser 
@type="compo" (ou créer un @type="main" comme pour le titre)

[FG] Il n’y a pas de valeur normalisée pour date/@type 
-->
      <date n="14" notAfter="1499-01-01" notBefore="1300-01-01" type="compo" when="1400-01-01"
        >14 et 15e s.</date>
      <date type="compo_periode">moyen</date>
      <date n="14_3" type="compo_sous_siecle">
debut
</date>
      <date notAfter="1499-12-31" notBefore="1300-01-01" type="ms" when="1400-01-01">14 et 15e s.</date>
      <!-- [FG] <dc:coverage> -->
      <region type="dialecte_auteur">non défini</region>
    </creation>
    <langUsage>
      <!-- [FG] <dc:language> -->
      <language ident="fro" usage="100">Le texte est entièrement écrit en vers en moyen français</language>
    </langUsage>
    <textDesc n="proverbes">
      <channel mode="w">print</channel>
      <constitution type="single"/>
      <derivation type="original">n/a</derivation>
      <!--
[FG] Cette information précieuse mérite d’être promue pour tous les textes 
CAHIER, cependant cet endroit, pertinent dans le contexte BFM, peut ne pas
convenir à d’autres éditeurs électroniques qui ne sont pas dans une logique de 
corpus. On propose à cette fin d’utiliser une liste de mots clés ci-dessous.

[AL] OK (voir ci-dessous). Je suis d'accord que ce système que la TEI a créé
pour le BNC, je crois, est un peu particulier et qu'il est préférable d'utiliser
des méchanismes plus génériques.
      -->
      <domain type="didactique"/>
      <factuality type="inapplicable"/>
      <interaction type="none"/>
      <preparedness type="prepared"/>
      <purpose type="narrative"/>
    </textDesc>
    <textClass>
      <catRef target="#forme_vers"/>
<!--
[FG] Liste de mots clés destinés à l’indexation sujet
    <keywords scheme="http://www.cahier.paris-sorbonne.fr/">
        <term type="domain">didactique</term>
    </keywords>

[AL] OK! Je n'ai pas pensé à ce méchanisme simple et élégant, que je pourrai 
aussi utiliser pour la forme et le genre.

[FG] Oui, par contre nous n’avons pas encore une spécification complète ici.
Tous les termes d’indexation pourront sortir en <dc:subject>,
il serait aussi très intéressant dans le contexte de CAHIER, de pouvoir inscrire
des catégories fiables pouvant servir de filtres.

-->
    </textClass>
  </profileDesc>
  <revisionDesc>
    <change when="2008-09-15">Dernière modification du texte</change>
    <change when="2012-06-14">Création de cet entête</change>
    <change when="2007-07-31" who="#KM">scannage (<name>Khadija Mahfoud</name>)</change>
    <change when="2008-02-14" who="#VO">préparation à la relecture 1 (<name>Vanessa Obry</name>)</change>
    <change when="2008-05-14" who="#SL">première relecture (<name>Sofia Lodén</name>)</change>
    <change when="2008-05-15" who="#VO">conversion en XML et balisage automatique (<name>Vanessa Obry</name>)</change>
    <change when="2008-07-31" who="#KM">océrisation (<name>Khadija Mahfoud</name>)</change>
    <change when="2008-09-01" who="#BS">deuxième relecture et vérification du balisage (<name>Bérénice Stoll</name>)</change>
    <change when="2008-09-15" who="#VO">validation finale (<name>Vanessa Obry</name>)</change>
    <change when="2008-10-21" who="#AL">création du descripteur (<name>Alexei Lavrentiev</name>)</change>
    <change when="2012-05-02" who="#AL">adaptation du balisage aux normes BFM TEI P5 (<name>Alexei Lavrentiev</name>)</change>
  </revisionDesc>
</teiHeader>

~~~~~~