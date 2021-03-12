# MOV ![Statut](https://img.shields.io/badge/-à_valider-blue)
## Description

Le format MOV ou QuickTime est un format conteneur pour des contenus multimédia. Créé en 2009 par Apple, il accompagnait le logiciel QuickTime de création et surtout de diffusion de vidéo. 

Ce format permet d'embarquer plusieurs pistes (_tracks_) qui peuvent contenir des données de plusieurs types : audio, video, texte (en particulier, pour les sous-titres). La piste peut contenir directement les données ou une simple référence à ces données localisées ailleurs.

Ce format a servi de base pour le format conteneur MPEG-4.

## Sociabilité

C'est un format propriétaire. 

Il tend, en particulier pour la diffusion, à être remplacé par le MPEG-4 qui est plus universel. Il reste répandu dans la communauté des utilisateurs d'ordinateurs Macintosh (qui comprend en particulier les producteurs de vidéo).

## Relations à d’autres formats

Il est la base du format MPEG-4 Partie 12.

Il peut embarquer un grand nombre de codecs audio et vidéo (voir https://en.wikipedia.org/wiki/QuickTime#QuickTime_framework). On peut citer notamment l'[Apple ProRes](ProRes).

Selon les cas, on parlera de QuickTime Video (ou movies), de QuickTime Audio ou même de QuickTime Image.

## Versions

Les spécifications de 2 versions du format ont été rendues publiques par Apple:
* la version [classique](https://developer.apple.com/standards/classic-quicktime/) qui date de 2001
* une version plus [moderne](https://developer.apple.com/library/archive/documentation/QuickTime/QTFF/QTFFPreface/qtffPreface.html#//apple_ref/doc/uid/TP40000939-CH202-TPXREF101) mise à jour en 2012

## Contenu

Les données video, audio, image ou texte sont embarquées dans des _«atomes»_ qui sont chacun identifiés par un type sur 4 octets (par exemple `avc1` pour du H.264 ou `mjpg` pour du Motion-JPEG).

## Organisme de maintenance et documentation de référence

Apple maintient ce format.
La documentation accessible est en ligne sur leur site. Voir la section [#Versions]

## Identifiants 

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q942350](https://www.wikidata.org/wiki/Q942350)    |
| Bibliothèque du Congrès  |   [fdd000052](http://www.loc.gov/preservation/digital/formats/fdd/fdd000052.shtml)  |
| PRONOM        |   [x-fmt/384](https://www.nationalarchives.gov.uk/PRONOM/x-fmt/384)     |
| File Format        |   [QuickTime](http://fileformats.archiveteam.org/wiki/QuickTime)     |

## Caractéristiques techniques
Un fichier au format MOV est constitué d'un arbre d'atomes qui décrivent les différentes parties du fichier.
Certains atomes embarquent du contenu tandis que d'autres servent à héberger des métadonnées techniques ou descriptives.
Chaque atome possède un type qui permet d'identifier le contenu qu'il embarque.

Par exemple, un [fichier video](https://developer.apple.com/library/archive/documentation/QuickTime/QTFF/QTFFChap2/qtff2.html#//apple_ref/doc/uid/TP40000939-CH204-SW1) au format MOV a un atome principal typé `moov` qui va faire référence à des atomes techniques (par exemple, un profile `prfl`) et des atomes de pistes (`trak`) qui vont porter les données.

## Métadonnées internes

Les métadonnées sont portées par des atomes particuliers, typés `meta`. 

La liste des clés utilisées par le logiciel QuickTime d'Apple est définie [ici](https://developer.apple.com/library/archive/documentation/QuickTime/QTFF/Metadata/Metadata.html#//apple_ref/doc/uid/TP40000939-CH1-SW37). Toutes ces clés commencent par le préfixe `com.apple.quicktime.`

L'[annexe D](https://developer.apple.com/library/archive/documentation/QuickTime/QTFF/QTFFAppenD/QTFFAppenD.html#//apple_ref/doc/uid/TP40000939-CH211-TPXREF101) explicite par exemple comment sont mappés les métadonnées d'autres formats vers le format MOV.

## Outils

L'environnement QuickTime d'Apple sert à produire ces fichiers. Initialement (en 1989) uniquement sur MacOs, il fonctionne aussi sous Windows depuis 1992.

L'outil d'analyse et d'extraction de métadonnées techniques pour la BnF est [`MediaInfo`](https://mediaarea.net/fr/MediaInfo), qui dispose d'une sortie native dans le format de métadonnées de caractérisation préféré par la BnF, MPEG-7. Au 1er février 2021, la sortie MPEG-7 de l'outil `MediaInfo` ne contient pas toutes les métadonnées de caractérisation souhaitées par la BnF.

L'outil [`ffmpeg`](https://www.ffmpeg.org/) permet le décodage et la conversion de ce format vers des formats de diffusion, comme par exemple le [MPEG4 H264](MPEG4_H264).

## Usage ou présence dans les collections de la BnF
Quelques exemples existent dans le cadre de dons numériques, actuellement dans le Système Audiovisuel de la BnF.

Des partenaires de la BnF (Centre Pompidou Virtuel ou Centre National du Cinéma) reçoivent ou produisent ce format pour les films numériques.