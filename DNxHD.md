# DNxHD ![Statut](https://img.shields.io/badge/-en_cours-yellow)
## Description


Le DNxHD ("Digital Nonlinear Extensible High Definition") est un codec de compression vidéo haute définition avec pertes pour une utilisation en post-production. Il s'agit d'une mise en œuvre de la norme SMPTE VC-3, réalisée par la société Avid. 
Il a été étendu en 2014 par le DNxHR ("Digital Nonlinear Extensible High Resolution") pour la prise en compte des résolutions supérieures de la 2K à la 8K.

Il offre un bon compromis entre qualité et compression.

## Sociabilité

Ce format est moins répandu que le codec [ProRes](ProRes) mais se situe sur le même segment d'utilisation.

## Relations à d’autres formats

DNxHD n'est que le codec de compression vidéo ; il est quasiment toujours embarqué dans un conteneur MXF, ou plus rarement dans un QuickTime (extension de fichier .mov). Bien qu'il soit théoriquement possible de l'accompagner d'un flux audio compressé, la pratique très majoritaire est de l'encoder en PCM non compressé (à vérifier).

Il est de même nature que le codec [ProRes](ProRes).

## Versions

Il existe plusieurs [types de compression](https://en.wikipedia.org/wiki/List_of_Avid_DNxHD_resolutions) :

* DNxHR 444 : échantillonné en 4:4:4 sur 12 bits (qualité cinéma)
* DNxHR HQX (High Quality) : échantillonné en 4:4:4 sur 12 bits (UHD/4K qualité broadcast)
* DNxHR HQ (High Quality) : échantillonné en 4:2:2 sur 8 bits
* DNxHR SQ (Standard Quality) : échantillonné en 4:2:2 sur 8 bits
* DNxHR LB (Low Bandwidth) : échantillonné en 4:2:2 sur 8 bits
* DNxHD 444 : échantillonné en 4:4:4 sur 10 bits ; permet un débit de 440 Mbit/s.
* DNxHD 220x et 220 : échantillonné en 4:2:2 sur 8 et 10 bits ; permet un débit de 220 Mbit/s.
* DNxHD 185X et 185 : échantillonné en 4:2:2 sur 8 et 10 bits ; permet un débit de 185 Mbit/s dans les projets à 25 im/s.
* DnxHD 145 : échantillonné en 4:2:2 sur 8 bits ; permet un débit de 145 Mbit/s.
* DNxHD 120 : échantillonné en 4:2:2 sur 8 bits ; permet un débit de 120 Mbit/s dans les projets à 25 im/s.
* DNxHD 100 : échantillonné en 4:2:2 sur 8 bits ; permet un débit de 100 Mbit/s.
* DNxHD 36 : échantillonné en 4:2:2 sur 8 bits ; permet un débit de 36 Mbit/s.

## Contenu
Le flux vidéo d'un fichier DnxHD/DNxHR peut présenter toutes les tailles de la HD (1280 x 720 ou 1920 x 1080) à la 8K.

## Organisme de maintenance et documentation de référence

Le format est documenté dans la norme SMPTE VC-3 qui regroupe :
* [ST 2019-1:2016](https://doi.org/10.5594/SMPTE.ST2019-1.2016) - SMPTE Standard - VC-3 Picture Compression and Data Stream Format
* RP 2019-2:2016 - SMPTE Recommended Practice - VC-3 Decoder and Bitstream Conformance
* ST 2019-3:2008 - ST 2019-3:2008 - SMPTE Standard - VC-3 Type Data Stream Mapping over SDTI
* ST 2019-4:2016 - ST 2019-4:2016 - SMPTE Standard - Mapping VC-3 Coding Units into the MXF Generic Container

## Identifiants

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     DNxHD [Q1154709](https://www.wikidata.org/wiki/Q1154709) <br/> DNxHR [Q22907882](https://www.wikidata.org/wiki/Q22907882)   |
| Bibliothèque du Congrès  |   non décrit  |
| PRONOM        |   non décrit  |

## Caractéristiques techniques
Ce codec fournit une compression avec pertes mais sans pertes visuelles. La compacité du format dépendra essentiellement du profil, du nombre d'images par seconde (la cadence) et de la résolution. Dans le tableau suivant, on présente le poids estimé des fichiers selon ces paramètres. Les valeurs de ces paramètres sont limitées à celles déterminées pour le dépôt d’œuvres cinématographiques. Le poids indiqué est indicatif ; il pourra différer légèrement car le débit du flux vidéo DNxHD est variable et en raison des caractéristiques du flux audio.

Issu de https://avid.secure.force.com/pkb/articles/en_US/White_Paper/DNxHR-Codec-Bandwidth-Specifications
|               |                               | Résolution 2K cinéma (2048 x 1080) |  | Résolution 4K cinéma (4096 x 2160) |                           |
|---------------|-------------------------------|------------------------------------|------------------------------------|--------------|---------------------------|
|               | Cadence en images par seconde | Débit                              | Poids estimé pour 1 heure          | Débit (Mo/s) | Poids estimé pour 1 heure |
| DNxHR HQ      | 24                            | 22,2 Mo/s                            | 80 Go                              | 88,88 Mo/s     | 320 Go                    |
|               | 25                            | 23,14 Mo/s                            | 83 Go                              | 92,68 Mo/s     | 334 Go                    |
| DNxHR HQX     | 24                            | 22,2 Mo/s                           | 80 Go                              | 88.88 Mo/s     | 320 Go                    |
|               | 25                            | 23,14 Mo/s                           | 83 Go                              | 92.68 Mo/s     | 334 Go                    |
| DNxHR 444     | 24                            | 44,39 Mo/s                           | 160 Go                             | 177.67 Mo/s    | 639 Go                    |
|               | 25                            | 46,29 Mo/s                           | 167 Go                             | 185.25 Mo/s    | 667 Go                    |

Bien que relativement lourd (ce qui explique qu'il n'est pas approprié pour la diffusion), il garde suffisamment d'information pour permettre de réaliser le montage.

## Métadonnées internes

Le codec DNxHD ne porte pas de métadonnées descriptives ; celles-ci, lorsqu'elle existe, sont codées dans le format conteneur associé.

Les métadonnées techniques internes ne sont pas connues.

## Outils

L'outil d'analyse et d'extraction de métadonnées techniques pour la BnF est [`MediaInfo`](https://mediaarea.net/fr/MediaInfo), qui dispose d'une sortie native dans le format de métadonnées de caractérisation préféré par la BnF, MPEG-7. Au 1er février 2021, la sortie MPEG-7 de l'outil `MediaInfo` ne contient pas toutes les métadonnées de caractérisation souhaitées par la BnF.

L'outil [`ffmpeg`](https://www.ffmpeg.org/) permet le décodage et la conversion de ce format vers des formats de diffusion, comme par exemple le [MPEG4 H264](MPEG4_H264).

## Usage ou présence dans les collections de la BnF

Il n'existe pas d'exemple connu dans les collections de la BnF

Des partenaires de la BnF (Centre National du Cinéma) reçoivent ce format pour les films numériques.