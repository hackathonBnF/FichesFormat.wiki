
EPUB
=============

## Description
EPUB est un format ouvert de distribution et d'échange pour les publications et documents numériques. Il permet de packager sous forme d'un fichier unique compressé des contenus textuels et images.

Pour répondre à l'arrivée des nouveaux petits écrans mobiles (2004 : premier e-reader ; 2007 : premiers Kindle et iPhone ; 2010 : premier iPad) EPUB, dès sa normalisation en 2007, emprunte au Web ses langages et sa logique fondamentale : ses contenus sont enrichis sémantiquement grâce à une structuration (X)HTML, et mis en forme grâce à CSS pour une adaptabilité maximale au dispositif d'affichage.

Une version EPUB 2.0.1 est approuvée en 2010. Suivent EPUB 3.0 en octobre 2011, EPUB 3.0.1 en juin 2014, et EPUB 3.2 en 2019 après qu'une version 3.1 ait fait long feu.

En 2020, et malgré l'ancienneté notable d'EPUB 3, c'est toujours EPUB 2.0.1 qui reste majoritaire dans la production française.

## Sociabilité
Dès 2010, EPUB est progressivement, puis très vite unanimement, adopté par les éditeurs français pour leur production de livres numériques. L'augmentation des capacités du format, avec la version 3.0 en octobre 2011, lui permet de répondre à un large éventail d'exigences éditoriales, englobant le rendu typographique, les mises en page complexes, l'enrichissement multimédias et l'interactivité.

La gestion des magazines, des publications scolaires, professionnelles et scientifiques reste certes encore délicate, mais EPUB propose des solutions.

Une exception à l'adoption d'EPUB par tous les acteurs de la chaîne du livre numérique (éditeurs, diffuseurs, distributeurs) est à signaler : la société Amazon, premier revendeur de livres numériques sur le marché français, exploite des formats propriétaires (dont la production repose très majoritairement sur une conversion d'EPUB).

## Relations à d’autres formats
**ZIP :** 
l'extension ".epub" cache une archive ZIP conforme. Une publication EPUB peut donc être décompressée et ses contenus ainsi rendus disponibles (en l'absence de DRM).

**XML et HTML :** 
à sa racine, une publication EPUB présente un fichier "container.xml" dans un répertoire "META-INF". Essentiellement, ce court fichier XML localise, dans l'arborescence interne, un autre fichier XML, lui aussi indispensable et dont l'extension est ".opf" (pour Open Packaging Format). Ligne de l'élément `<rootfile>` de "container.xml" :
`<rootfile full-path="OEBPS/content.opf" media-type="application/oebps-package+xml"/>`.

Les "documents de contenu" d'EPUB 3 sont des fichiers XHTML. À ce titre, ils doivent se conformer aux syntaxes HTML et XML, et peuvent intégrer des langages XML spécifiques : MathML pour la gestion des équations mathématiques, par exemple, ou SVG.

**CSS :**
relier les fichiers XHTML à une ou des feuilles de style CSS n'est pas une obligation, mais une recommandation fonctionnelle.

## Versions
Avec le passage de la version 2 à la version 3, en octobre 2011, les capacités techniques du format augmentent fortement.
- Le support d'HTML 5 rend possible le codage d'une accessibilité native et l'intégration de contenus audio et vidéo.
- La synchronisation audio/texte (Media Overlays) est un outil supplémentaire pour l'accessibilité native.
- Le support de CSS 3 améliore la gestion des flux textuels et permet la prise en charge des écritures idéogrammatiques, verticales ou "right-to-left" (arabe et hébreu par exemple) : le format s'internationalise.
- Le support de JavaScript permet le codage d'une interactivité contenus/lecteur.

On notera enfin qu'EPUB 3 prévoit une exception au principe d'adaptabilité des contenus en permettant, lorsqu'une nécessité éditoriale l'impose, de figer les pages de la publication : on parle alors de "fixed-layout".

Quel futur pour EPUB 3.2 ?
Le W3C semble satisfait de la maturité du format dans sa version actuelle, et en fait la promotion, notamment dans l'objectif d'augmenter sa représentation dans la production éditoriale (au détriment d'EPUB 2.0.1, donc).

Un format parallèle, WEB PUBLICATION, est cependant à l'étude, qui ferait le lien entre publication packagée offline et disponibilité sur le Web. Le format est actuellement présenté comme "une collection de ressources, organisées ensemble par le biais d'un manifeste avec un ordre de lecture par défaut, [...] identifiable de façon unique et pouvant être présentée à l'aide des technologies Open Web Platform".

## Contenu
EPUB 3 peut intégrer les formats suivants :
- images : GIF, JPEG, PNG, SVG
- audio : MP3, MP4
- video : MP4
- Fonts : TTF, OTF, WOFF, WOFF2

## Organisme de maintenance et documentation de référence
Jusqu'en février 2017, c'est l'IDPF (International Digital Publishing Forum) qui maintient et promeut le format. Relais est passé depuis au W3C, avec qui l'IDPF a fusionné à cette date.

On pourra consulter :
- comme porte d'entrée vers la très riche documentation du W3C son "EPUB 3.2 W3C Community Group Final Report" : [https://www.w3.org/publishing/epub3/index.html](https://www.w3.org/publishing/epub3/index.html)
- un assessment de la British Library sur tous les formats ebook : [https://wiki.dpconline.org/images/0/04/EBook_Summary_Assessment_v1.0.pdf](https://wiki.dpconline.org/images/0/04/EBook_Summary_Assessment_v1.0.pdf)
- un équivalent de la Library of Congress sur la famille de formats EPUB : [https://www.loc.gov/preservation/digital/formats/fdd/fdd000310.shtml](https://www.loc.gov/preservation/digital/formats/fdd/fdd000310.shtml)

## Identifiants

Registre | Identifiant
--- | --- 
Bibliothèque du Congrès	| [fdd000310](https://www.loc.gov/preservation/digital/formats/fdd/fdd000310.shtml) (famille EPUB), [fdd000278](http://www.loc.gov/preservation/digital/formats/fdd/fdd000278.shtml) (EPUB 2), [fdd000308](http://www.loc.gov/preservation/digital/formats/fdd/fdd000308.shtml) (EPUB 3)
Wikidata | [Q475488](https://wikidata.org/wiki/Q475488)
PRONOM | [fmt/483](https://www.nationalarchives.gov.uk/pronom/fmt/483)  
Just Solve the File Format Problem | [EPUB](http://fileformats.archiveteam.org/wiki/EPUB)

## Caractéristiques techniques

## Métadonnées internes
C'est le fichier OPF (voir _supra_ : "Relations à d’autres formats") qui centralise les métadonnées (Dublin Core et Schema.org) dans sa première section `<metadata>`.
La deuxième - `<manifest>` - détaille les ressources de la publication. La troisième - `<spine>` - fixe l'ordre de lecture des chapitres XHTML.

## Outils connus par la BnF
Il serait vain ici de vouloir lister les gestionnaires de bibliothèques ou les lecteurs d'EPUB.

Méritent, à notre sens, d'être signalés :
- **InDesign**, comme logiciel PAO exportant le format.
- **Sigil**, comme éditeur open source, permettant la correction ou la création _ex nihilo_ du format ([https://sigil-ebook.com/](https://sigil-ebook.com/)).
- **Thorium**, comme lecteur pour Windows 10, MacOS et Linux, développé par EDRLab : [https://www.edrlab.org/software/thorium-reader/](https://www.edrlab.org/software/thorium-reader/)

Par ailleurs, il existe un outil officiel de validation - **EPUBCheck** - aujourd'hui dans sa version 4.2.2. Exécutable en ligne de commande ou utilisable comme une bibliothèque Java, il vérifie la conformité d'un fichier aux spécifications du format, dont il prend en charge les versions 2 et 3 ([https://github.com/w3c/epubcheck](https://github.com/w3c/epubcheck)).

On peut lui adjoindre un autre outil de vérification, spécifiquement du codage de l'accessibilité : **Ace**, développé par le DAISY Consortium ([https://github.com/daisy/ace](https://github.com/daisy/ace)).

## Format(s) de métadonnées de caractérisation

## Usage ou présence dans les collections de la BnF

Plusieurs milliers de documents patrimoniaux sont disponibles aux formats EPUB 2 et 3 dans la bibliothèque numérique de la BnF, [Gallica](https://gallica.bnf.fr/services/engine/search/sru?operation=searchRetrieve&exactSearch=false&collapsing=true&version=1.2&query=(dc.format%20all%20%22epub%22)&suggest=10&keywords=).

Le [Référentiel ePub 3](https://www.bnf.fr/sites/default/files/2018-11/referentiels_num_epub3.pdf)
présente les attentes de la BnF en matière de production de livres électroniques au format EPUB. Il détaille notamment les modalités de conversion des contenus patrimoniaux de la bibliothèque vers ce format.

Dans le cadre de la loi relative au droit d'auteur et droits voisins dans la société de l'information dite Loi DADVSI, la BnF a pour mission de collecter, conserver et donner accès à tous les livres numériques au format EPUB diffusés au public par voie électronique en France. Ainsi, les livres numériques au format EPUB qui sont téléchargeables librement en ligne font l’objet d’une collecte automatique par moissonnage grâce à un robot-crawler, dans le cadre du dépôt légal du web. Les EPUB collectés de cette manière sont consultables grâce à l'application Archives de l'internet uniquement dans les salles de recherche de la BnF et les bibliothèques de dépôt légal imprimeur en région. Cependant, la majorité des ouvrages au format EPUB mis à disposition du public dans le circuit commercial n'étant pas librement téléchargeables, le dépôt légal de ces livres numériques nécessite donc la mise en place d’un circuit spécifique, qui implique un dépôt de leurs publications à la BnF par les déposants. Ainsi, les livres numériques au format EPUB sans mesure technique de protection (Digital Rights management) collectés par dépôt des éditeurs sont accessibles grâce à l'application Gallica Intra Muros uniquement dans les salles de recherche de la BnF.

Le dispositif PLATON (PLAteforme de Transfert d'Ouvrages Numériques) accueille les fichiers source éditeurs au format EPUB, ainsi que les fichiers EPUB adaptés par les organismes transcripteurs dans le cadre de l'exception handicap au droit d'auteur. Ces fichier sont destinés à l'usage d'un public empêché de lire.  