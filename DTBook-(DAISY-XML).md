# DTBook (DAISY XML)  ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description
DTBook (acronyme de DAISY Digital Talking Book), également appelé DAISY XML, est un format XML de description de documents utilisé en particulier pour produire des livres numériques aux formats EPUB 2.0 et [DAISY Talking Book](https://daisy.org/activities/standards/daisy/structure-guidelines/the-daisy-digital-talking-book/). 

DTBook a été développé par le [Consortium Daisy](https://daisy.org/)  comme format de fichier accessible pour les personnes en situation de handicap. Il met l'accent sur l'encodage structurel des contenus et sur la description des éléments visuels. Il est défini par une DTD ([ANSI/NISO Z39.86-2005 (R2012) Specifications for the Digital Talking Book](https://www.niso.org/publications/ansiniso-z3986-2005-r2012-specifications-digital-talking-book)). 

Ce format est principalement utilisé selon trois déclinaisons : 
- audio avec navigation : le contenu audio est fourni, ainsi qu'une structure de navigation au sein du contenu,
- audio et texte synchronisé, avec navigation : le texte complet est fourni, et il est synchronisé avec sa transcription audio,
- texte seul, avec navigation : le texte complet est fourni, sans transcription audio.


## Sociabilité
Le format DAISY est largement employé pour la création de contenus numériques accessibles sous la forme de livres audio synchronisés avec le plein texte. La BnF utilise sa forme texte seul comme format pivot accessible des ouvrages patrimoniaux qu'elle diffuse au format EPUB 3 dans Gallica. 

## Relations à d’autres formats
DAISY et EPUB sont liés de par leur histoire : 
- le Consortium DAISY a participé à la création du format EPUB au sein de l'IDPF. DAISY XML est un format de contenu reconnu par EPUB 2.0,
- le Consortium DAISY est fortement engagé dans la création et la maintenance du format EPUB 3, nativement accessible.


## Versions
Le format DAISY est utilisé en versions 2 et 3.

## Contenu
DAISY est un format conteneur qui inclut : 
- un manifeste au format OEPS 1.2 (Open eBook Publication Structure 1.2), maintenu par l'IDPF,
- des contenus audio et images,
- des contenus textuels au format XML DTBook,
- une table de navigation au format NCX (Navigation Control file for XML), format également maintenu par le consortium DAISY. La table est généralement dérivée de façon automatique à partir des contenus XML,
- un mécanisme de synchronisation audio/texte basé sur le langage [SMIL 2.0](https://www.w3.org/TR/2005/REC-SMIL2-20050107/) (Synchronized Multimedia Integration Language).

La BnF utilise le format XML DTBook, sans manifeste OEPS ni table NCX, pour diffuser les contenus textuels des livres numériques au format EPUB 3 qu'elle produit. Cette production s'appuie sur un référentiel de numérisation ([Référentiel DAISY](https://www.bnf.fr/sites/default/files/2018-11/ref_num_daisy.pdf))

## Organisme de maintenance et documentation de référence
Le consortium DAISY est l'organisme de maintenance.

## Identifiants

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q1155804](https://www.wikidata.org/wiki/Q1155804)    |
|   Bibliothèque du Congrès  |    [fdd000053](https://www.loc.gov/preservation/digital/formats/fdd/fdd000053.shtml)   |

## Caractéristiques techniques
Outre les points évoqués supra, mentionnons : 
- le support des formats audio MPEG-4 AAC, MPEG-1/2 Layer III (MP3), Linear PCM - RIFF WAVE
- le support des formats image JPEG, PNG, SVG
- le standard ne prévoit pas de méthode de création d'un paquet numérique (tel la compression ZIP du format EPUB).


## Métadonnées internes
Des métadonnées descriptives peuvent être embarquées dans l'élément metadata du manifeste, selon le formalisme Dublin Core.

## Outils
Le format XML DTBook est validé conformément à la DTD dtbook 2005-3.

L’outil DAISY [Pipeline](http://www.daisy.org/pipeline), via le script "DTBookValidator.taskScript", vérifie la conformité du fichier DTBook à la DTD et sa cohérence (fichiers images, notes non référencées, liens sans cible, etc.).
>pipeline.bat scripts\verify\DTBookValidator.taskScript --input=fichier_a_valider.xml


- la caractérisation (l’extraction de métadonnées techniques ou de provenance signifiantes),

- et, le cas échéant, la production ou la conversion.



## Format(s) de métadonnées de caractérisation
Lors du versement de Paquets d'informations dans son magasin numérique, la BnF met en œuvre, pour les fichiers dans des formats qu'elle connaît ou maîtrise, un outil d'analyse (cité dans la section [Outils](#Outils)) qui produit un rapport technique sur le fichier. Ce rapport suit de préférence un formalisme standard qu'on cite ici, avec un lien vers la fiche décrivant le format de métadonnées techniques en question.


## Usage ou présence dans les collections de la BnF
La BnF utilise le format XML DTBook, sans manifeste OEPS ni table NCX, pour diffuser les contenus textuels des livres numériques au format EPUB 3 qu'elle produit. Ces formats sont téléchargeables dans la bibliothèque numérique Gallica.