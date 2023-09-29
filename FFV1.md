# FFMPEG video codec version 1 (FFV1) (codec) ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description

Créé en 2003 par le développeur Michael Niedermayer afin de disposer d'un format de flux audio _open source_ pour le logiciel [`ffmpeg`](https://ffmpeg.org/), FFV1 définit un algorithme de compression sans perte intra-trame _(la compression est interne à chaque image, à l'inverse de la compression inter-trames, qui élimine la redondance sur une succession d'images)_. Cette compression permet d'atteindre un ratio de compression de 40 % par rapport au même flux non compressé. FFV1 s'appuie sur des technologies éprouvées et déjà anciennes pour éviter les risques liés aux brevets logiciels (**CPO-LIB**).

_Une présentation succincte de l'histoire et de l’usage du format, ainsi que de son statut : ouvert, c'est-à-dire **documenté** (CPO-DOC) et **libre d'utilisation** (CPO-LIB), ou propriétaire. On y détaille également d'éventuels intitulés alternatifs sous lesquels est connu le format._

## Qualité et caractéristiques du flux

**Dans le cas d'un format de flux ou « codec »**, mentionner ici les caractéristiques minimales et maximales de qualité permises par le format (profondeur et fréquence d'échantillonnage, nombre de canaux, etc.).

FFV1 gère les images en niveaux de gris, YUV et RVB, avec ou sans canal alpha (transparence), sans limitation en matière de profondeur d'échantillonnage (en pratique, on constate des valeurs de 8 à 16 bits par composante).

## Sociabilité

Une évaluation du niveau d’adoption du format (CPO-SOC), de sa(ses) **communauté(s) d'utilisateurs** et du niveau de support logiciel et matériel (CPO-OUT).

## Relations à d’autres formats
On précise ici
- si le format est une extension, une restriction ou s’inspire simplement d’un autre format ;
- si le format a des ancêtres et/ou des successeurs officiels.

## Versions

La version actuelle est la version 3.
* La version 0 ne gérait que du 8 bits par composante ;
* La version 1 a supprimé cette limitation, permettant ainsi de gérer théoriquement n'importe quelle profondeur d'échantillonnage ;
* La version 3 ajoute la gestion de plusieurs « pavés » par image.

(La version 2 a été abandonnée avant d'être publiée.)

Contrairement à [AVC/H.264](H264) ou [ProRes](ProRes), le format FFV1 ne définit pas de profils de performance.

## Conteneur
On détaille ici la nature des **contenus additionnels embarqués** (CPO-ADD) et leurs usages. La section en lien [Métadonnées internes](#Métadonnées) fournit plus de détails sur ce type de contenu précis.

Dans le cas d'un format conteneur, on précisera les formats ou les codecs embarqués des différents flux de données. Dans le cas d’un codec, on précisera dans quels conteneurs il peut être embarqué, et s’il existe un rapport particulier avec l’un d’eux.
## Organisme de maintenance et documentation de référence

Depuis 2021, FFV1 fait l'objet d'une RFC (norme d'Internet maintenue par l'IETF) : [RFC 8493](https://www.rfc-editor.org/rfc/rfc9043), de statut _informational_.

Cette section donne l'identifiant du standard / de la norme décrivant le format ou à défaut son site officiel, ainsi que, le cas échéant, de la documentation additionnelle ou des études exhaustives sur le format dans une perspective de préservation à long terme.

Chaque ressource web doit avoir été collectée par Internet Archive ; la référence doit mentionner à la fois la ressource dans cet entrepôt et l'URL actuelle de la ressource. Ex. : 
* Spécification du DSF : _DSF File Format Specification_, Sony, v. 1.01 [URL actuelle](https://dsd-guide.com/sites/default/files/white-papers/DSFFileFormatSpec_E.pdf), [version archivée](https://web.archive.org/web/20220623042026/https://dsd-guide.com/sites/default/files/white-papers/DSFFileFormatSpec_E.pdf).

Dans le cas où l'URL n'a pas été collectée par IA, se rendre sur [le site](https://web.archive.org/) et demander la collecte en entrant l'URL dans la fenêtre de texte en bas à droite, intitulée "Save page now".
## Identifiants
On indiquera dans cette section le(s) identifiant(s) correspondant au format dans les registres de formats [_Sustainability of Digital Formats_](https://www.loc.gov/preservation/digital/formats/)  de la Bibliothèque du Congrès, [Wikidata](https://www.wikidata.org/), [PRONOM](http://www.nationalarchives.gov.uk/PRONOM/) de _The National Archives_ et le wiki [_Just Solve the File Format Problem_](http://fileformats.archiveteam.org).

Extension(s) : on indique ici la ou les extensions officielles ou fréquemment utilisées.

|  Registre    |   Identifiant  |
| :------------| :------------- |
| Wikidata   |     [Q579857](https://www.wikidata.org/wiki/Q579857)    |
| Bibliothèque du Congrès  |   [fdd000341](https://www.loc.gov/preservation/digital/formats/fdd/fdd000341.shtml)  |
| PRONOM        |     |
| Just Solve the File Format Problem  |   [FFV1](http://fileformats.archiveteam.org/wiki/FFV1)     |

## Caractéristiques techniques

L'algorithme de compression FFV1 est [relativement simple](https://retokromer.ch/publications/JFP_96.html) **(CPO-SIM)**, comparé notamment à l'algorithme [JPEG 2000](JPEG2000) sans perte, donc plus rapide que lui et avec un ratio de compression légèrement supérieur (**CPO-COM**).

Chaque image (_frame_) du flux FFV1 est découpé en pavés (_slices_) qui peuvent disposer chacune d'une empreinte CRC-32 (CPO-ROB). Ce découpage permet également le [_multi-threading_](https://fr.wikipedia.org/wiki/Multithreading), donc l'accélération des processus d'encodage et décodage si le matériel le permet.

On décrira ici les caractéristiques techniques ayant un impact sur la durabilité des données, en particulier sur les critères de **compacité** (CPO-COM, notamment le ou les algorithme(s) de compression disponibles), **simplicité** (CPO-SIM), **mécanismes de protection** (CPO-PRO), **robustesse** (CPO-ROB), **transparence** (CPO-TRA) et **indépendance / autonomie** (CPO-AUT).

## Métadonnées internes

Lorsque le format peut embarquer des métadonnées internes, qu'elles soient descriptives, de provenance ou techniques, on signalera dans cette section le type d’information et le formalisme de ces métadonnées.

## Outils connus par la BnF

FFV1 est le codec privilégié de l'outil libre ffmpeg.

La société MediaArea, sponsorisée par de nombreuses institutions de conservation internationales, a développé l'outil [RAWcooked](https://mediaarea.net/RAWcooked) qui permet de convertir un flux vidéo brut (une séquence d'images en [TIFF](TIFF) ou [DPX](https://fr.wikipedia.org/wiki/Digital_Picture_Exchange)) vers un fichier [MKV](MKV) FFV1 [FLAC](FLAC). (Cette transformation est intégralement réversible.)

On citera dans cette section les outils que la BnF considère comme particulièrement utiles pour réaliser :
- la caractérisation ;
- la validation du format ;
- et, le cas échéant, la production ou la migration.

On mentionnera  si l'une des versions de l'outil est préférable à une autre.
## Usage ou présence dans les collections de la BnF
Cette section décrit le ou les usage(s) majoritaire(s) du format à la BnF, et signale dans quels cas des fichiers de ce format ont intégré les collections de l'établissement.