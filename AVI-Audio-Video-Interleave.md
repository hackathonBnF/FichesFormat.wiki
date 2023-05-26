## Description

Le format AVI ou _Audio Video Interleave_ est un format conteneur pour des contenus vidéo et audio. Créé en novembre 1992 par Microsoft, il appartient à la famille des formats Windows Media. Il s'agit d'un format propriétaire maintenu par Microsoft, qui publie néanmoins ses spécifications. 
Le format AVI s'aparente au _Resource Interchange File Format_ (RIFF). 

Des extensions au format conteneur AVI ont été développées par le groupe Matrox OpenDML en février 1996. OpenDML permet notamment de dépasser la limite des 2 Go que le vieux format AVI imposait, ou encore d'ajouter un tag spécifiant le ratio de l'image. Elles sont soutenues par Microsoft et la norme est appelée officieusement « AVI 2.0 ».

Le format conteneur AVI permet de réunir en un seul fichier une piste vidéo et 99 pistes audio au maximum, en utilisant différents codecs vidéo et audio. 
Les fichiers AVI ont l’extension `.avi`.

--
Des réserves sont émises car certaines informations, par exemple la date originelle de création, le Timecode, peuvent être perdues lors du «réemballage» (rewrapping) des autres containers dans les métadonnées AVI.

## Relations à d’autres formats
On précise ici
- si le format est une extension, une restriction ou s’inspire simplement d’un autre format ;
- si le format a des ancêtres et/ou des successeurs officiels.
## Versions
Les spécifications de deux versions du format ont été rendues publiques par Microsoft et Matrox OpenDML:
* la version [1.0](https://web.archive.org/web/20160317062723/http:/www.kk.iij4u.or.jp/~kondo/wave/mpidata.txt) Multimedia Programming Interface and Data Specifications 1.0 third party
* la version [1.02](https://web.archive.org/web/20191226055430/http://www.morgan-multimedia.com/download/odmlff2.pdf) OpenDML AVI File Format Extensions Version 1.02

[AVI RIFF File Reference](https://docs.microsoft.com/en-us/windows/win32/directshow/avi-riff-file-reference) Documentation from Microsoft.

[DV Data in the AVI File Format](https://learn.microsoft.com/en-us/windows/win32/directshow/dv-data-in-the-avi-file-format) Documentation from Microsoft.

[wiki.multimedia](https://wiki.multimedia.cx/index.php/Microsoft_Audio/Video_Interleaved)

[AVI format documentation](http://www.alexander-noe.com/video/documentation/avi.pdf)

[John McGowan's AVI Overview](http://www.jmcgowan.com/avi.html)

[Type-1 vs. Type-2 DV AVI Files](https://learn.microsoft.com/en-us/windows/win32/directshow/type-1-vs--type-2-dv-avi-files) Documentation from Microsoft.

## Contenu / Conteneur
On détaille ici la nature des **contenus additionnels embarqués** (CPO-ADD) et leurs usages. La section en lien [Métadonnées internes](#Métadonnées) fournit plus de détails sur ce type de contenu précis.

Dans le cas d'un format conteneur, on précisera les formats ou les codecs embarqués des différents flux de données. Dans le cas d’un codec, on précisera dans quels conteneurs il peut être embarqué, et s’il existe un rapport particulier avec l’un d’eux.
## Organisme de maintenance et documentation de référence
Cette section donne l'identifiant du standard / de la norme décrivant le format ou à défaut son site officiel, ainsi que, le cas échéant, de la documentation additionnelle ou des études exhaustives sur le format dans une perspective de préservation à long terme.

Chaque ressource web doit avoir été collectée par Internet Archive ; la référence doit mentionner à la fois la ressource dans cet entrepôt et l'URL actuelle de la ressource. Ex. : 
* Spécification du DSF : _DSF File Format Specification_, Sony, v. 1.01 [URL actuelle](https://dsd-guide.com/sites/default/files/white-papers/DSFFileFormatSpec_E.pdf), [version archivée](https://web.archive.org/web/20220623042026/https://dsd-guide.com/sites/default/files/white-papers/DSFFileFormatSpec_E.pdf).

Dans le cas où l'URL n'a pas été collectée par IA, se rendre sur [le site](https://web.archive.org/) et demander la collecte en entrant l'URL dans la fenêtre de texte en bas à droite, intitulée "Save page now".
## Identifiants
On indiquera dans cette section le(s) identifiant(s) correspondant au format dans les registres de formats [_Sustainability of Digital Formats_](https://www.loc.gov/preservation/digital/formats/)  de la Bibliothèque du Congrès, [Wikidata](https://www.wikidata.org/), [PRONOM](http://www.nationalarchives.gov.uk/PRONOM/) de _The National Archives_ et le wiki [_Just Solve the File Format Problem_](http://fileformats.archiveteam.org).

Extension(s) : on indique ici la ou les extensions officielles ou fréquemment utilisées.


|  Registre    |   Identifiant  |
| :------------| :------------- |
| Wikidata   |     [Q209054](https://www.wikidata.org/wiki/Q209054)    |
| Bibliothèque du Congrès  |   [fdd000059](http://www.loc.gov/preservation/digital/formats/fdd/fdd000059.shtml)  |
| PRONOM        |   [fmt/5](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=655)     |
| Just Solve the File Format Problem  |   [AVI](http://fileformats.archiveteam.org/wiki/AVI)     |

## Caractéristiques techniques
On décrira ici les caractéristiques techniques ayant un impact sur la durabilité des données, en particulier sur les critères de **compacité** (CPO-COM, notamment le ou les algorithme(s) de compression disponibles), **simplicité** (CPO-SIM), **mécanismes de protection** (CPO-PRO), **robustesse** (CPO-ROB), **transparence** (CPO-TRA) et **indépendance / autonomie** (CPO-AUT).
## Métadonnées internes
Lorsque le format peut embarquer des métadonnées internes, qu'elles soient descriptives, de provenance ou techniques, on signalera dans cette section le type d’information et le formalisme de ces métadonnées.
## Outils connus par la BnF
On citera dans cette section les outils que la BnF considère comme particulièrement utiles pour réaliser :
- la caractérisation ;
- la validation du format ;
- et, le cas échéant, la production ou la migration.

On mentionnera  si l'une des versions de l'outil est préférable à une autre.
## Usage ou présence dans les collections de la BnF
Cette section décrit le ou les usage(s) majoritaire(s) du format à la BnF, et signale dans quels cas des fichiers de ce format ont intégré les collections de l'établissement.