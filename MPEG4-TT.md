# MPEG-4 TT (Codec) ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description

Le MPEG-4 Timed Text, appelé aussi MPEG-4 Partie 17, est un codec de sous-titres défini dans la MPEG-4 (partie 17). Ce codec est streamable, ce qui est le principal effet recherché. Il est conçu pour être embarqué dans un conteneur soit [[MP4]] soit [3GP](https://fr.wikipedia.org/wiki/3GP).


Sa standardisation et sa grande intégration au sein d'un fichier MP4 en font un bon candidat pour la préservation dans ce cas.

## Qualité et caractéristiques du flux

Le flux de sous-titres est défini dans des atomes typés `tx3g`.

Le contenu textuel est encodé en UTF-8 ou UTF-16.

Le reste de l'information est inspiré du XML et permet de coder notamment le style et le positionnement.




Le projet GPAC a défini un formalisme textuel (`.ttxt`) pour permettre à son outil MP4Box de manipuler ce [format](https://wiki.gpac.io/Howtos/subtitles/Subtitling-with-GPAC/).

## Sociabilité

Le codec MPEG4-TT est couramment utilisé au sein d'un fichier vidéo MP4.

## Relations à d’autres formats

Il existe un lien structurel entre le format [conteneur MP4](MP4) et le codec Timed Text: le premier est normalisé dans la partie 14 de la norme MPEG-4 (elle-même basée sur la partie 12 : « Format ISO de base pour les fichiers médias »), le second dans la partie 17.


## Versions

## Contenu (pour un format conteneur) / Conteneur (pour un format de flux ou « codec »)

## Organisme de maintenance et documentation de référence

Le format est normalisé par le groupe [_Moving Picture Experts Group_](https://fr.wikipedia.org/wiki/Moving_Picture_Experts_Group) qui maintient la norme  ISO/IEC 14496-17 (MPEG-4 Partie 17).

Le norme ISO est la MPEG-4 partie 17 : [ISO/IEC 14496-17:2006](https://www.iso.org/standard/39478.html) « Coding of audio-visual objects
Part 17: Streaming text format ».

Cette description peut aussi être trouvée au niveau de l'organisme de normalisation pour la téléphonie mobile ETSI (_European Telecommunications Standards Institute_) sous le code [3GPP TS 26.245](https://www.etsi.org/deliver/etsi_ts/126200_126299/126245/11.00.00_60/ts_126245v110000p.pdf)

## Identifiants

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q3273131](https://www.wikidata.org/wiki/Q3273131) |


## Caractéristiques techniques

Le format est plutôt complexe (CPO-SIM) puisqu'il se trouve entremelé avec les autres flux et peu transparent (CPO-TRA).

Comme il s'agit d'un format binaire, il est plutôt compact (CPO-COM), et assez robuste (CPO-ROB) puisqu'il est streamable ce qui garantit que la perte de quelques blocs n'empêche pas le décodage du reste.

Il n'inclut pas de mécanismes de protection (CPO-PRO).

## Métadonnées internes

Les en-têtes de chaque _frame_ intègrent des métadonnées techniques.

## Outils connus par la BnF

L'outil d'analyse et d'extraction de métadonnées techniques pour la BnF est [`MediaInfo`](https://mediaarea.net/fr/MediaInfo).

L'outil [ffmpeg](https://ffmpeg.org/) peut le prendre comme flux en entrée ou en sortie.

Les outils de visualisation, tels [VLC](https://www.videolan.org/index.fr.html) ou [Media Player Classic (MPC)](https://mpc-hc.org/), savent décoder et montrer ce type de flux.

## Usage ou présence dans les collections de la BnF

Ce codec est utilisé à la BnF comme l'un des codecs possibles de fourniture des sous-titres pour le dépôt légal, dans le cas où la vidéo associée est fournie en MP4.

