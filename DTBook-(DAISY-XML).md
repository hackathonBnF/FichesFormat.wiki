# DTBook (DAISY XML)  ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description
DTBook (acronyme de DAISY Digital Talking Book), également appelé DAISY XML, est un format XML de description de documents utilisé en particulier dans les livres numériques au format EPUB 2.0 et [DAISY Talking Book](https://daisy.org/activities/standards/daisy/structure-guidelines/the-daisy-digital-talking-book/). 

DTBook a été développé par le [Consortium Daisy](https://daisy.org/)  comme format de fichier accessible mettant l'accent sur l'encodage structurel des contenus et sur la description des éléments visuels. Il est défini par une DTD ([ANSI/NISO Z39.86-2005 (R2012) Specifications for the Digital Talking Book](https://www.niso.org/publications/ansiniso-z3986-2005-r2012-specifications-digital-talking-book)). 

Ce format est principalement utilisé selon trois déclinaisons : 
- audio avec navigation : le contenu audio est fourni, ainsi qu'une structure de navigation au sein du contenu,
- audio et texte synchronisé : le texte complet est fourni, et il est synchronisé avec sa transcription audio,
- texte seul : le texte complet est fourni, sans transcription audio.


## Sociabilité
Le format DAISY est largement employé pour la création de contenus numériques accessibles sous la forme de livres audio synchronisés avec le plein texte. La BnF utilise sa forme texte seul comme format pivot accessible des ouvrages patrimoniaux qu'elle diffuse au format EPUB 3 dans Gallica. 

## Relations à d’autres formats
DAISY et EPUB sont liés de par leur histoire : 
- le Consortium DAISY a participé à la création du format EPUB au sein de l'IDPF. DAISY XML est un format de contenu reconnu par EPUB 2.0,
- le Consortium DAISY est fortement engagé dans la création et la maintenance du format EPUB 3, nativement accessible.


## Versions
Le format DAISY existe en versions 2 et 3.

## Contenu
DAISY est un format conteneur qui peut embarquer : 
- des contenus audio et images,
- des contenus textuels au format XML DTBook, 
- une table de navigation au format NCX (Navigation Control file for XML), format également maintenu par le consortium DAISY,
- un mécanisme de synchronisation audio/texte basé sur le langage [SMIL 2.0](https://www.w3.org/TR/2005/REC-SMIL2-20050107/) (Synchronized Multimedia Integration Language).

## Organisme de maintenance et documentation de référence
Le consortium DAISY est l'organisme de maintenance.

## Identifiants
On indiquera dans cette section le(s) identifiant(s) correspondant au format dans les registres de formats [_Sustainability of Digital Formats_](https://www.loc.gov/preservation/digital/formats/)  de la _Library of Congress_, [Wikidata](https://www.wikidata.org/), [PRONOM](http://www.nationalarchives.gov.uk/PRONOM/) de _The National Archives_ et le wiki [_Just Solve the File Format Problem_](http://fileformats.archiveteam.org) .

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q1155804](https://www.wikidata.org/wiki/Q1155804)    |
|   Bibliothèque du Congrès  |    [fdd000053](https://www.loc.gov/preservation/digital/formats/fdd/fdd000053.shtml)   |
| PRONOM        |   [fmt/](https://www.nationalarchives.gov.uk/PRONOM/fmt/)     |
| Just Solve the File Format Problem      |   [XXX](http://fileformats.archiveteam.org/wiki/)     |

## Caractéristiques techniques
Codecs, encodages, compression et tous autres paramètres ayant un impact sur la durabilité des données.

## Métadonnées internes
Lorsque le format peut embarquer des métadonnées internes, qu'elles soient descriptives ou techniques, on signalera dans cette section le type d’information et le formalisme de ces métadonnées.

## Outils
Outils recommandés par la BnF pour réaliser
- la caractérisation (l’extraction de métadonnées techniques ou de provenance signifiantes),
- la validation (la conformité à la spécification) du format : http://www.daisy.org/z3986/2005/dtbook-2005-3.dtd

- et, le cas échéant, la production ou la conversion.

On mentionnera également si l'une des versions de l'outil est préférable à une autre.

S’il en existe plusieurs pour une même fonction, le ou les outil(s) effectivement utilisé(s) par la BnF est (sont) identifiés par des caractères **gras**.
## Format(s) de métadonnées de caractérisation
Lors du versement de Paquets d'informations dans son magasin numérique, la BnF met en œuvre, pour les fichiers dans des formats qu'elle connaît ou maîtrise, un outil d'analyse (cité dans la section [Outils](#Outils)) qui produit un rapport technique sur le fichier. Ce rapport suit de préférence un formalisme standard qu'on cite ici, avec un lien vers la fiche décrivant le format de métadonnées techniques en question.

_Note : les outils mentionnés ne proposent pas toujours une sortie dans le formalisme souhaité. Il est dans ce cas nécessaire d’opérer une conversion._
## Usage ou présence dans les collections de la BnF
Cette section décrit le ou les usage(s) majoritaires du format à la BnF, et le cas échéant signale dans quels cas des fichiers de ce format ont intégré les collections de l'établissement.