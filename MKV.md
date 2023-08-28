# Matroska (conteneur)

## Description

Le format MKV ou Matroska est un format conteneur multimédia open source et basé sur la structure EBML (Extensible Binary Meta Language). Il est issu d’un projet démarré en 2002 visant à créer un format de conteneur pouvant encapsuler dans un seul fichier un nombre illimité de flux vidéo, audio, d’images, de sous-titres, des métadonnées ainsi que d'autres types de données tels que des données "complexes"(logos, des boutons et des commandes).

En 2010, il a été annoncé que le format audio/vidéo WebM serait basé sur un profil du format de conteneur Matroska avec la vidéo VP8 et l'audio Vorbis.

En octobre 2014, Microsoft confirme que Windows 10 prendrait en charge le format Matroska.

versions 1, 2, 3 et 4 de Matroska

Les versions 1 à 3 de Matroska ne sont plus maintenues.

Les extensions de fichiers Matroska sont .mkv pour la vidéo (peut inclure des sous-titres ou de l'audio), .mk3d pour la vidéo stéréoscopique, .mka pour les fichiers audio uniquement (peuvent inclure des sous-titres), et .mks pour les sous-titres uniquement.

## Relations à d’autres formats
_On précise ici_
_- si le format est une extension, une restriction ou s’inspire simplement d’un autre format ;_
_- si le format a des ancêtres et/ou des successeurs officiels._
## Versions

versions 1, 2, 3 et 4 de Matroska

Les versions 1 à 3 de Matroska ne sont plus maintenues.

## Contenu / Conteneur
_On détaille ici la nature des **contenus additionnels embarqués** (CPO-ADD) et leurs usages. La section en lien [Métadonnées internes](#Métadonnées) fournit plus de détails sur ce type de contenu précis._

_Dans le cas d'un format conteneur, on précisera les formats ou les codecs embarqués des différents flux de données. Dans le cas d’un codec, on précisera dans quels conteneurs il peut être embarqué, et s’il existe un rapport particulier avec l’un d’eux._
## Organisme de maintenance et documentation de référence

[Matroska Media Container — Homepage](https://www.matroska.org/index.html)

[Matroska v4 element specification](https://matroska.org/technical/elements.html)


## Identifiants
On indiquera dans cette section le(s) identifiant(s) correspondant au format dans les registres de formats [_Sustainability of Digital Formats_](https://www.loc.gov/preservation/digital/formats/)  de la Bibliothèque du Congrès, [Wikidata](https://www.wikidata.org/), [PRONOM](http://www.nationalarchives.gov.uk/PRONOM/) de _The National Archives_ et le wiki [_Just Solve the File Format Problem_](http://fileformats.archiveteam.org).

Extension(s) : on indique ici la ou les extensions officielles ou fréquemment utilisées.

|  Registre    |   Identifiant  |
| :------------| :------------- |
| Wikidata   |     [Q223535](https://www.wikidata.org/wiki/Q223535)    |
| Bibliothèque du Congrès  |   [fdd000342](https://www.loc.gov/preservation/digital/formats/fdd/fdd000342.shtml)<br>[fdd000374](https://www.loc.gov/preservation/digital/formats/fdd/fdd000374.shtml) MKV avec codec V210<br>[fdd000343](https://www.loc.gov/preservation/digital/formats/fdd/fdd000343.shtml)  MKV avec codec FFV1<br>[fdd000344](https://www.loc.gov/preservation/digital/formats/fdd/fdd000344.shtml) MKV avec codec H.264<br>[fdd000345](https://www.loc.gov/preservation/digital/formats/fdd/fdd000345.shtml) MKV avec codec MPEG-2<br>[fdd000375](https://www.loc.gov/preservation/digital/formats/fdd/fdd000375.shtml) MKV avec codec YUY2<br>[fdd000376](https://www.loc.gov/preservation/digital/formats/fdd/fdd000376.shtml) MKV avec codec UYVY<br>[fdd000347](https://www.loc.gov/preservation/digital/formats/fdd/fdd000347.shtml) MKV avec codec MP3<br>[fdd000346](https://www.loc.gov/preservation/digital/formats/fdd/fdd000346.shtml) MKV avec codec LPCM<br>[fdd000542](https://www.loc.gov/preservation/digital/formats/fdd/fdd000542.shtml) MKV avec codec AAC  |
| PRONOM        |   [fmt/569](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=1357)     |
| Just Solve the File Format Problem  |   [MKV](http://fileformats.archiveteam.org/wiki/MKV)     |

## Caractéristiques techniques
On décrira ici les caractéristiques techniques ayant un impact sur la durabilité des données, en particulier sur les critères de **compacité** (CPO-COM, notamment le ou les algorithme(s) de compression disponibles), **simplicité** (CPO-SIM), **mécanismes de protection** (CPO-PRO), **robustesse** (CPO-ROB), **transparence** (CPO-TRA) et **indépendance / autonomie** (CPO-AUT).
## Métadonnées internes
Le format MKV définit une liste de _tags_ descriptifs de niveau conteneur, définis dans [cette page](https://www.matroska.org/technical/tagging.html).
## Outils connus par la BnF
La société MediaArea, sponsorisée par de nombreuses institutions de conservation internationales, a développé l'outil [RAWcooked](https://mediaarea.net/RAWcooked) qui permet de convertir un flux vidéo brut (une séquence d'images) vers un fichier MKV [FFV1](FFV1) [FLAC](FLAC). (Cette transformation est intégralement réversible.)

Matroska dispose d'un outil de validation officiel : [mkvalidator](https://matroska.org/downloads/mkvalidator.html).

On citera dans cette section les outils que la BnF considère comme particulièrement utiles pour réaliser :
- la caractérisation ;
- la validation du format ;
- et, le cas échéant, la production ou la migration.

On mentionnera  si l'une des versions de l'outil est préférable à une autre.
## Usage ou présence dans les collections de la BnF
Cette section décrit le ou les usage(s) majoritaire(s) du format à la BnF, et signale dans quels cas des fichiers de ce format ont intégré les collections de l'établissement.