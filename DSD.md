# DSD ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description
Cette fiche décrit à la fois :
* le codec audio DSD (_Direct Stream Digital_) ;
* le format de fichier conteneur DSD IFF (_DSD Interchange File Format_) ;
* le format de fichier conteneur DSF (_DSD Stream File_).

Le **DSD** est une marque et un procédé de stockage numérique des signaux audio commercialisé par Philips et Sony en 1999. Il est utilisé sur les [Super Audio CD (SA-CD)](https://fr.wikipedia.org/wiki/Super_Audio_CD) et dans le monde de la production, de l'archivage et de l'édition audio dématérialisée de très haute qualité. Développé par des entreprises privées, le format est propriétaire mais sa spécification est publiée par Philips. Le DSD utilise la méthode d'encodage des signaux analogiques en signaux numériques appelée [modulation Sigma Delta (SDM)](https://www.thdstudio.com/Conversion-Delta-Sigma.htm) sur un bit à une fréquence très élevée.

Le format conteneur **DFF** (_Direct Stream Digital Interchange File Format_, extension : .dff), mis au point par Philips en 2000, est utilisé dans le monde de la production musicale. Le format conteneur **DSF** (_DSD Stream File_, extension : .dsf) mis au point par Sony apparaît en 2005 est très similaire au précédent mais est optimisé pour l'échange par _streaming_ et inclut des métadonnées au format ID3v2 permettant notamment d'embarquer des visuels.

## Sociabilité

Originellement conçu pour encoder du son sur le Super Audio CD (SA-CD), le DSD est désormais également utilisé pour l'échange de son nativement dématérialisé.

Le format DSDIFF est géré par les logiciels et matériels audiovisuels. Il est utilisé pour la production musicale et l’archivage du son, qu'il soit nativement numérique ou numérisé.

L'emploi du format DSDIFF peut être fait sur des système d'exploitation Windows, Mac et Linux

## Relations à d’autres formats
Le DSD Interchange File Format est une spécialisation du format [_Interchange File Format_](https://fr.wikipedia.org/wiki/Interchange_file_format).

Le format de flux audio DSD dispose d'une compression sans perte permettant de réduire de 50 à 70% la taille du flux.

Afin de permettre l'édition et le mastering, le signal DSD doit être temporairement converti en [DXD](https://fr.wikipedia.org/wiki/Digital_eXtreme_Definition) pour être traité.

## Versions

La version actuelle du format DSD est 1.5, stabilisée depuis 2004.

## Contenu

Le DSD utilise une technique de numérisation Sigma-Delta à très haute fréquence d’échantillonnage. Le DSD64 pour 64 fs (« fs » signifiant Frequency Sampling et 1 fs = échantillonnage CD-audio = 44100 Hz). L’échantillonnage d’un SA-CD est donc de 2 822 400 bits par seconde, et quantifié sur 1 bit unique, ce qui offre une bande passante allant jusqu’à 80 kHz voire 100 kHz et une plage dynamique de 120 dB.

Il existe plusieurs "qualités" de DSD. Le **DSD64** est le plus ancien et est utilisé dans le SACD, puis est apparu le **DSD128** ou double-rate DSD, le **DSD256** ou quad-rate DSD, le **DSD512** ou octuple-rate DSD et le **DSD1024**. Leurs noms correspondent respectivement à 64 fois, 128 fois, 256 fois, 512 et 1024 fois la fréquence utilisée pour le CD-audio, avec réciproquement des fréquences d’échantillonnage de 2,8 MHz, 5,6 MHz, 11,2 MHz, 22,57 MHz et 45,158 MHz.

Le DSD peut contenir des informations audio numériques non compressées (DSD) ou compressées sans perte appelée _Direct Stream Transfer_ (DST) et fournir de 2 à 6 canaux (stéréo et/ou signal multicanal).

## Organisme de maintenance et documentation de référence
La documentation de référence sur les formats utilisant DSD est maintenue par les entreprises Philips et Sony. La spécification IFF, développée initialement par _Electronic Arts_, est diffusée par différentes tierces personnes.
* Spécification du DSD IFF : [_Direct Stream Digital Interchange File Format, DSDIFF Version 1.5 - PHILIPS_](https://dsd-guide.com/sites/default/files/white-papers/DSDIFF_1.5_Spec.pdf) ;
* Spécification du format conteneur générique IFF : [_"EA IFF 85" Standard for Interchange Format Files_](https://www.martinreddy.net/gfx/2d/IFF.txt) ;
* [_Recommended usage of DSDIFF version 1.5 - PHILIPS_](https://www.sonicstudio.com/pdf/dsd/DSDIFF_1.5_RecommendedUsage.pdf) ;
* Spécification du DSF : [_DSF File Format Specification_, Sony, v. 1.01](https://dsd-guide.com/sites/default/files/white-papers/DSFFileFormatSpec_E.pdf) ;
* Spécification du DSD dans un SA-CD : [_Super Audio CD System Description, part 2: Audio Specification_](https://archive.org/details/super-audio-cd-system-description/SACDspecP2audio_200%20contents/).

## Identifiants

Extension : .dff.

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q1227499](https://www.wikidata.org/wiki/Q1227499) pour DSD   |
|   Bibliothèque du Congrès  |    [fdd000245](https://www.loc.gov/preservation/digital/formats/fdd/fdd000245.shtml) pour le format de fichier DSDIFF<br>[fdd000230](https://www.loc.gov/preservation/digital/formats/fdd/fdd000230.shtml) pour le codec DSD  |
| PRONOM        |    |
| Just Solve the File Format Problem      |   [DSD](http://fileformats.archiveteam.org/wiki/DSD)     |
## Caractéristiques techniques

Les fichiers DSDIFF sont d'une taille importante. Le format est donc particulièrement adapté dans les cas où l'espace de stockage n'est pas contraint et ou l’objectif est de conserver un signal de très haute qualité et très peu manipulé. Une méthode de compression sans perte, [DST](https://fr.wikipedia.org/wiki/Direct_Stream_Digital#Technologie_de_compression_sans_pertes_:_le_DST), est utilisée afin de réduire par un facteur 2 ou 3 le poids du signal DSD.

Le flux audio DSD compressé (DST) peut comprendre une empreinte CRC par _frame_.
 
Par ailleurs, il est à noter que le signal DSD est plus difficilement manipulable, en ce qui concerne des traitements audionumériques de postproduction. Ces opérations nécessitent le plus souvent une opération de conversion en LPCM aux formats DXD ou WAVE.

## Métadonnées internes

Le format conteneur DSD IFF, comme tout format basé sur le standard IFF, peut embarquer des métadonnées internes basiques dans un _chunk_ `info`, comme le format [WAVE](WAVE). Néanmoins, il ne s'agit pas d'une pratique courante et les fichiers DSD IFF comportant des métadonnées internes sont rares.

Le format conteneur DSF, en revanche, est conçu pour embarquer des métadonnées internes au format ID3v2.

## Outils

L'outil d'analyse et d'extraction de métadonnées techniques pour la BnF est [`MediaInfo`](https://mediaarea.net/fr/MediaInfo), qui dispose d'une sortie native dans le format de métadonnées de caractérisation préféré par la BnF, MPEG-7.

## Usage ou présence dans les collections de la BnF

En 2018, une opération exceptionnelle de numérisation de bandes « master » audio analogiques originales et de très grandes qualités ont conduit à l’utilisation du format DSD256. Dans le même temps, une conversion en  WAVE (PCM - 24 bits - 96 kHz) a été réalisée pour des besoins de consultation et de facilité de postproduction.

Par ailleurs sont présents dans les collections des supports SA-CD édités et entrés par dépôt légal. Pour le moment, seul la couche « CD » a été recopiée (PCM - 16 bits - 44,1 kHz) et sauvegardée au format WAVE.
