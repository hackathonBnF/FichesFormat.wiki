# XML-ALTO ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description et sociabilité
ALTO (_Analyzed Layout and Text Object_) est un schéma XML standardisé, qui permet de stocker les informations relatives à la structure physique et au texte extrait par OCR (_Optical Character Recognition_ : reconnaissance optique de caractères) d'une page d'un document numérisé (livre, revue ou journal).

Très adapté à la conservation à long terme des données issues de la conversion en mode texte de documents numérisés, ALTO a été adopté par de nombreuses institutions dans leur processus de numérisation, au rang desquelles on compte la Bibliothèque du Congrès des États-Unis, les Bibliothèques nationales du Danemark, Finlande, France, Nouvelle-Zélande, Pays-Bas, Singapour, l'Université de Harvard, la Bibliothèque interuniversitaire CUJAS, etc. (liste complète [ici](https://github.com/altoxml/documentation/wiki/implementers)).

ALTO est au demeurant très utile pour l'exploitation et la valorisation des collections numériques. Les coordonnées matricielles qu'il contient peuvent par exemple servir de support au développement d'applications de surlignage d’occurrences sur une image de page (voir [Gallica](https://gallica.bnf.fr/accueil/fr/content/accueil-fr?mode=desktop), la bibliothèque numérique de la BnF).

## Relations à d’autres formats
Un fichier ALTO est un fichier XML.
Il est conçu pour être utilisé comme une extension du schéma XML METS (_Metadata Encoding and Transmission Schema_). METS renseigne sur la structure logique de la page - nature sémantique des blocs de texte par exemple : titre, partie d'article, légende d'illustration, etc. -, tandis qu'ALTO expose les chaînes de caractères constituant ces blocs, et les localise sur la matrice de l'image de la page.
Lorsqu'ils coexistent, METS et ALTO sont reliés entre eux par un système de pointeurs et de références ; mais les instances ALTO peuvent exister en tant que documents autonomes, indépendamment de METS.

## Versions
Les schémas ALTO sont mis à jour avec des nombres entiers quand leurs modifications interrompent la compatibilité descendante (version 1 à 2, par exemple), et des décimales quand elles ne l'interrompent pas (4.0 à 4.1, par exemple).
Depuis juillet 2020, le schéma est dans sa version [4.2](http://www.loc.gov/standards/alto/v4/alto-4-2.xsd).

Versions antérieures :
* [4.1](http://www.loc.gov/standards/alto/v4/alto-4-1.xsd) (mai 2019) ;
* [4.0](http://www.loc.gov/standards/alto/v4/alto-4-0.xsd) (janvier 2018) ;
* [3.1](http://www.loc.gov/standards/alto/v3/alto-3-1.xsd) (janvier 2016) ;
* [3.0](http://www.loc.gov/standards/alto/v3/alto-3-0.xsd) (août 2014) ;
* [2.1](http://www.loc.gov/standards/alto/alto.xsd) (février 2014) ;
* [2.0](http://www.loc.gov/standards/alto/v2/alto-2-0.xsd) (janvier 2010) ;
* [1.4](http://www.loc.gov/standards/alto/v1/alto-1-4.xsd) (août 2007).

## Contenu
Un fichier XML ALTO est composé de 3 sections principales, sous la racine `<alto>` :
* `<Description>` (voir _infra_, Métadonnées internes)
* `<Styles>`
* `<Layout>`

La section `<Styles>` liste les polices de composition reconnues par le moteur OCR, avec certaines de leurs caractéristiques (hauteur, couleur, graisse...), et des informations sur la morphologie des paragraphes.

La section `<Layout>` expose le contenu lui-même, par page (élément `<Page>`). Chaque page se compose d'un `<PrintSpace>` encadré par des marges haute, droite, basse et gauche : 5 aires rectangulaires qui ne peuvent pas se chevaucher, où se répartissent les objets graphiques (`<Illustration>` et `<GraphicalElement>`) ou textuels identifiés par le moteur OCR lors de ses opérations de segmentation. Les `<TextBlock>` sont les unités essentielles de ces derniers. Ils sont divisés en lignes (`<TextLine>`) où le caractère espace (`<SP>`) sert à séparer les chaînes de caractères (`<String>`) et où les hyphens (`<HYP>`) sont identifiés comme séparateur de chaînes devant être fusionnées.

## Organisme de maintenance et documentation de référence
La société CCS Content Conversion Specialists GmbH, qui avait joué un rôle crucial dans le développement d'ALTO depuis sa création lors du projet [METAe](http://meta-e.aib.uni-linz.ac.at/), l'a maintenu jusqu'en août 2009.  La bibliothèque du Congrès est devenue l'agence officielle de maintenance du schéma, . À ce moment-là, LC a mis en place un comité de rédaction pour aider à façonner et à défendre ALTO. Le Conseil supervise ainsi la maintenance du schéma XML ALTO et contribue à favoriser son utilisation dans la communauté des bibliothèques numériques.



La documentation de référence du format METS est constituée par le [_METS Primer_ (manuel)](http://www.loc.gov/standards/mets/METSPrimer.pdf), basé sur la version 1.6. Une [introduction en français aux principales caractéristiques du format](http://www.loc.gov/standards/mets/METSOverview.v2_fr.html) est également disponible.

Les deux usages principaux de METS à la BnF sont décrits par les référentiels de numérisation : le [référentiel d'enrichissement des métadonnées METS](https://www.bnf.fr/sites/default/files/2018-11/ref_num_metadonnees_mets.pdf) pour les fichiers de métadonnées de numérisation ("manifestes") et le [référentiel d'enrichissement du texte](https://www.bnf.fr/sites/default/files/2018-11/ref_num_enr_texte.pdf) pour l'encodage de l'OLR.

## Identifiants
## Caractéristiques

## Métadonnées internes
La section `<Description>` du fichier XML, enfant en première position de la racine `<alto>`, contient des métadonnées auto-descriptives ; entre autres : décompte d'éléments, logiciel OCR utilisé, et expression en pourcentage du taux de fidélité de l'OCR.

## Outils
METS étant un format XML, il est indispensable de disposer d'un éditeur XML complet pour le manipuler, le valider et l'éditer.
La validation est réalisée à l'aide du [schéma XSD officiel](http://www.loc.gov/standards/alto/v4/alto-4-2.xsd).

## Format de métadonnées de caractérisation
## Usage ou présence dans les collections de la BnF
