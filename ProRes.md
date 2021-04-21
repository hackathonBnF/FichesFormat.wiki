# ProRes (codec) ![Statut](https://img.shields.io/badge/-validée-success)
## Description
ProRes est un codec propriétaire de compression vidéo avec perte développé par Apple Inc. pour une utilisation en post-production (non pour la diffusion, donc) qui prend en charge toutes les résolutions, de la SD à la 8K. Il est le successeur de l'Apple Intermediate Codec et a été lancé en 2007 avec le logiciel de montage, Final Cut Studio 2.

Il offre un bon compromis entre qualité et compression.
## Sociabilité
Ce format est très répandu pour la post-production de contenus vidéo, notamment pour le cinéma, mais aussi pour les documentaires et autres programmes destinés à la télévision, particulièrement dans sa famille de profils 422. Quoique moins répandus, ses profils 4444 sont notamment utilisés pour la réalisation de publicités.
## Relations à d’autres formats
ProRes n'est que le codec de compression vidéo ; il est quasiment toujours embarqué dans un [conteneur QuickTime](MOV) (extension de fichier .mov). Bien qu'il soit théoriquement possible de l'accompagner d'un flux audio compressé, la pratique très majoritaire est de l'encoder en PCM non compressé.

Il a le même usage que le codec [Avid DNxHD](DNxHD).
## Versions
On distingue plusieurs profils du codec, introduits successivement par Apple. Les différences majeures entre les profils 422 et 4444 résident dans le débit (supérieur pour les profils 4444), la profondeur couleur (10 bits pour les profils 422, jusqu'à 12 bits pour les profils 4444, ce qui donne à ces derniers une plus grande précision dans la restitution des couleurs) et le sous-échantillonnage de la chrominance (4:2:2 pour les profils 422, 4:4:4 pour les profils 4444). Les profils sont les suivants, classés par niveau de qualité croissant :
* 422 Proxy ;
* 422 LT ;
* 422 ;
* 422 HQ ;
* 4444 ;
* 4444 XQ.

## Contenu
Le flux vidéo d'un fichier ProRes peut présenter toutes les tailles, de la SD (720x480 ou 720x576) à la 8K.

## Organisme de maintenance et documentation de référence

Le format n'est pas documenté à proprement parler, mais Apple a dévoilé une partie de sa structure interne dans un [_white paper_](https://www.apple.com/final-cut-pro/docs/Apple_ProRes_White_Paper.pdf).

En outre, le site Multimedia Wiki fournit quelques [informations techniques](https://wiki.multimedia.cx/index.php/Apple_ProRes).

## Identifiants

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q47246311](https://www.wikidata.org/wiki/Q47246311)    |
| Bibliothèque du Congrès  |   Famille des profils 422 : [fdd000389](http://www.loc.gov/preservation/digital/formats/fdd/fdd000389.shtml)  |
| PRONOM        |   [fmt/797](https://www.nationalarchives.gov.uk/PRONOM/fmt/797)     |
## Caractéristiques techniques
Ce codec fournit une compression avec perte mais celle-ci n'est pas visible à l’œil nu. La compacité du format dépendra essentiellement du profil, du nombre d'images par seconde (la cadence) et de la résolution. Dans le tableau suivant, on présente le poids estimé des fichiers selon ces paramètres. Les valeurs de ces paramètres sont limitées à celles déterminées pour le dépôt d’œuvres cinématographiques. Le poids est indicatif ; il pourra différer légèrement car le débit du flux vidéo ProRes est variable et en raison des caractéristiques du flux audio.
|               |                               | Résolution 2K cinéma (2048 x 1080) |  | Résolution 4K cinéma (4096 x 2160) |                           |
|---------------|-------------------------------|------------------------------------|------------------------------------|--------------|---------------------------|
|               | Cadence en images par seconde | Débit                              | Poids estimé pour 1 heure          | Débit (Mb/s) | Poids estimé pour 1 heure |
| ProRes 422 LT | 24                            | 93 Mb/s                            | 42 Go                              | 350 Mb/s     | 157 Go                    |
|               | 25                            | 97 Mb/s                            | 44 Go                              | 365 Mb/s     | 164 Go                    |
| ProRes 422 HQ | 24                            | 201 Mb/s                           | 91 Go                              | 754 Mb/s     | 339 Go                    |
|               | 25                            | 210 Mb/s                           | 94 Go                              | 786 Mb/s     | 354 Go                    |
| ProRes 4444   | 24                            | 302 Mb/s                           | 136 Go                             | 1131 Mb/s    | 509 Go                    |
|               | 25                            | 315 Mb/s                           | 142 Go                             | 1180 Mb/s    | 531 Go                    |

Le format ProRes conserve suffisamment d'information pour permettre de réaliser le montage, d'où son poids relativement important (il n'est donc pas adapté à la diffusion).
## Métadonnées internes
Le codec ProRes ne porte pas de métadonnées descriptives ; celles-ci, lorsqu'elles existent, sont codées dans le format conteneur associé.

Les métadonnées techniques internes ne sont pas connues du fait du caractère propriétaire du codec.

## Outils connus par la BnF
Depuis 2008, le logiciel Quicktime dispose d'un décodeur gratuit permettant de lire les fichiers ProRes sur un système d'exploitation Windows ou Mac.

L'outil d'analyse et d'extraction de métadonnées techniques pour la BnF est [`MediaInfo`](https://mediaarea.net/fr/MediaInfo), qui dispose d'une sortie native dans le format de métadonnées de caractérisation préféré par la BnF, MPEG-7. Au 1er février 2021, la sortie MPEG-7 de l'outil `MediaInfo` ne contient pas toutes les métadonnées de caractérisation souhaitées par la BnF.

L'outil [`ffmpeg`](https://www.ffmpeg.org/) permet le décodage et la conversion de ce format vers des formats de diffusion, comme par exemple le [MP4](MP4) [H.264](H264).

## Usage ou présence dans les collections de la BnF
Quelques exemples existent dans le cadre de dons numériques, actuellement dans le Système Audiovisuel de la BnF.

Des partenaires de la BnF (Centre Pompidou Virtuel, Centre National du Cinéma) reçoivent ou produisent ce format pour conserver des contenus audiovisuels nativement numériques.