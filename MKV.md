# Matroska (MKV) (conteneur) ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description

Le format Matroska, également nommé « MKV » pour _Matroska Video_ selon son extension, est un format conteneur audiovisuel _open source_ et basé sur la structure EBML (_Extensible Binary Meta Language_). Il est issu d’un projet démarré en 2002 visant à créer un format de conteneur « streamable » pouvant  embarquer dans un seul fichier un nombre illimité de flux vidéo et audio, d'images et de sous-titres, ainsi que des métadonnées et d'autres types de données tels que des menus (similaires à ceux des DVD) et des données « complexes » (logos, boutons et commandes).

## Sociabilité
La communauté de la préservation numérique s'oriente vers ce format conteneur (avec un flux vidéo au format [FFV1](FFV1) et un flux audio au format [FLAC](FLAC) ou [LPCM](WAVE) pour les images animées depuis plusieurs années, que ce soit pour les films ou la vidéo. Depuis 2023, la Bibliothèque du Congrès le classe parmi ses formats préférés (il était jusque-là considéré comme « acceptable »).

En octobre 2014, Microsoft a confirmé que Windows 10 prendrait en charge le format Matroska.

## Relations à d’autres formats

Le format Matroska s'appuie sur le format [_Extensible Binary Meta Language_ (EBML)](https://fr.wikipedia.org/wiki/Extensible_Binary_Meta_Language), un dérivé d'XML sous forme binaire.

Le format vidéo WebM est basé sur un profil du format de conteneur Matroska, complété par un flux vidéo au format VP8 et un flux audio au format Vorbis.

## Versions

La version actuelle de Matroska est la version 4. Les versions 1 à 3 ne sont plus maintenues (leur documentation est toujours accessible mais aucune évolution ne sera proposée pour ces versions).

## Contenu
Un fichier MKV peut contenir plusieurs « segments » contenant eux-mêmes des pistes. Les pistes peuvent avoir les types suivants : `video`, `audio`, `complex`, `logo`, `subtitles`, `buttons`, `control`, `metadata`.

Un conteneur MKV peut également embarquer des fichiers attachés arbitraires (notamment : illustrations, polices pour afficher les sous-titres, etc.).

Un des objectifs de Matroska était d'intégrer des menus similaires à ceux d'un DVD, mais [la spécification](https://matroska.org/technical/menu.html) reste, sur ce point et à la date de janvier 2024, à l'état de brouillon.

Ange Albertini a réalisé [une description visuelle de la structure d'un fichier MKV](https://github.com/corkami/pics/blob/master/binary/mkv.png).

## Organisme de maintenance et documentation de référence

Matroska est un projet _open source_ réunissant de multiples contributeurs. L'organisation de maintenance, la _Matroska Development Team_, est une association de loi 1901 basée en France (le développeur principal, Steve Lhomme, étant français). En outre, la communauté de la préservation numérique a lancé [un processus de normalisation auprès de l'IETF](https://datatracker.ietf.org/doc/draft-ietf-cellar-matroska/) porté par le groupe _Codec Encoding for LossLess Archiving and Realtime transmission_ (CELLAR), avec le soutien de la société MediaArea.

Les spécifications complètes du format sont également publiées sur le [site officiel de Matroska](https://www.matroska.org/index.html).

Matroska étant basé sur EBML, [la RFC 8794 décrivant ce dernier](https://datatracker.ietf.org/doc/rfc8794/) est applicable.

## Identifiants
Les extensions de fichiers Matroska sont .mkv pour la vidéo (peut inclure des sous-titres ou de l'audio), .mk3d pour la vidéo stéréoscopique, .mka pour les fichiers audio uniquement (peuvent inclure des sous-titres), et .mks pour les sous-titres uniquement.

Le type MIME, non officiel, est `video/x-matroska`. On notera qu'on trouve également `audio/x-matroska` lorsque seul un flux audio est présent dans le conteneur.

|  Registre    |   Identifiant  |
| :------------| :------------- |
| Wikidata   |     [Q223535](https://www.wikidata.org/wiki/Q223535)    |
| Bibliothèque du Congrès  |   [fdd000342](https://www.loc.gov/preservation/digital/formats/fdd/fdd000342.shtml)<br>[fdd000374](https://www.loc.gov/preservation/digital/formats/fdd/fdd000374.shtml) MKV avec codec V210<br>[fdd000343](https://www.loc.gov/preservation/digital/formats/fdd/fdd000343.shtml)  MKV avec codec FFV1<br>[fdd000344](https://www.loc.gov/preservation/digital/formats/fdd/fdd000344.shtml) MKV avec codec H.264<br>[fdd000345](https://www.loc.gov/preservation/digital/formats/fdd/fdd000345.shtml) MKV avec codec MPEG-2<br>[fdd000375](https://www.loc.gov/preservation/digital/formats/fdd/fdd000375.shtml) MKV avec codec YUY2<br>[fdd000376](https://www.loc.gov/preservation/digital/formats/fdd/fdd000376.shtml) MKV avec codec UYVY<br>[fdd000347](https://www.loc.gov/preservation/digital/formats/fdd/fdd000347.shtml) MKV avec codec MP3<br>[fdd000346](https://www.loc.gov/preservation/digital/formats/fdd/fdd000346.shtml) MKV avec codec LPCM<br>[fdd000542](https://www.loc.gov/preservation/digital/formats/fdd/fdd000542.shtml) MKV avec codec AAC  |
| PRONOM        |   [fmt/569](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=1357)     |
| Just Solve the File Format Problem  |   [MKV](http://fileformats.archiveteam.org/wiki/MKV)     |

## Caractéristiques techniques

La **résilience (CPO-ROB)** est un des atouts du format Matroska, conçu notamment pour être utilisé par _streaming_.

On décrira ici les caractéristiques techniques ayant un impact sur la durabilité des données, en particulier sur les critères de **compacité** (CPO-COM, notamment le ou les algorithme(s) de compression disponibles), **simplicité** (CPO-SIM), **mécanismes de protection** (CPO-PRO), **robustesse** (CPO-ROB), **transparence** (CPO-TRA) et **indépendance / autonomie** (CPO-AUT).
## Métadonnées internes
Le format MKV définit [une liste de _tags_ descriptifs](https://www.matroska.org/technical/tagging.html) applicables à différents niveaux (à des niveaux supérieurs au fichier - album, collection, etc. - et à des niveaux inférieurs - piste, chapitre, etc.). On consultera également [la page décrivant la structure des éléments](https://www.matroska.org/technical/elements.html) pour les métadonnées descriptives des pistes (langue, nature et usage des pistes audio et textuelles : sous-titres malentendants, audiodescription, etc.).

Le format gère notamment le chapitrage.
## Outils connus par la BnF

La _Matroska Development Team_ propose des [bibliothèques logicielles _open source_](https://matroska.org/downloads/libraries.html) en C/C++ pour manipuler les fichiers Matroska. L'outil [ffmpeg](https://ffmpeg.org/) gère également le format. Une [liste d'outils tiers](https://www.matroska.org/downloads/third_party.html) maintenue par les développeurs de Matroska est accessible sur leur site.

L'outil [mkvtoolnix](https://www.matroska.org/downloads/mkvtoolnix.html) permet de créer des conteneurs MKV à partir de contenus audiovisuels (`mkvmerge`), d'analyser un fichier MKV et ses pistes (`mkvinfo`), d'en extraire des flux (`mkvextract`) et d'en éditer les métadonnées internes (`mkvpropedit`). 

Matroska dispose d'un outil de validation officiel : [mkvalidator](https://matroska.org/downloads/mkvalidator.html).

La société MediaArea, sponsorisée par de nombreuses institutions de conservation internationales, a développé deux outils prévus pour traiter des conteneurs MKV :
* [RAWcooked](https://mediaarea.net/RAWcooked) qui permet de convertir un flux vidéo brut (une séquence d'images en [TIFF](TIFF) ou [DPX](https://fr.wikipedia.org/wiki/Digital_Picture_Exchange)) vers un fichier MKV [FFV1](FFV1) [FLAC](FLAC). (Cette transformation est intégralement réversible.) ;
* [MediaConch](https://mediaarea.net/MediaConch) (pour Media CONformance CHecker) qui permet de valider des fichiers vidéo MKV [FFV1](FFV1) [PCM](WAVE), de définir un profil d'application, c'est-à-dire des contrôles supplémentaires contraignant la valeur de métadonnées du rapport de MediaInfo.

On mentionnera  si l'une des versions de l'outil est préférable à une autre.
## Usage ou présence dans les collections de la BnF
Cette section décrit le ou les usage(s) majoritaire(s) du format à la BnF, et signale dans quels cas des fichiers de ce format ont intégré les collections de l'établissement.