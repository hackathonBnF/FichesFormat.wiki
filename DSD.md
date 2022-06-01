# DSD Interchange File Format ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description
Cette fiche décrit à la fois le codec audio DSD (_Direct Stream Digital_) et le format de fichier DSD IFF (_DSD Interchange File Format_). Le **DSD** est une marque et un procédé de stockage numérique des signaux audio commercialisé par Philips et Sony en 1999. Il est utilisé sur les [Super Audio CD (SA-CD)](https://fr.wikipedia.org/wiki/Super_Audio_CD) et dans le monde de la production, de l'archivage et de l'édition audio dématérialisée de très haute qualité.

Le DSD utilise la méthode d'encodage des signaux analogiques en signaux numériques appelée [modulation Sigma Delta (SDM)](https://www.thdstudio.com/Conversion-Delta-Sigma.htm) sur un bit à une fréquence très élevée.

Le premier support d'édition DSD stéréo et multicanal est le Super Audio CD (SA-CD). Développé par Sony et Philips et est documenté dans le Scarlet Book de 1999. 
Le format conteneur de fichier d'enregistrement et d'échange est le **DSDIFF** (Direct Stream Digital Interchange File Format), son extension de fichier .dff et est utilisé dans le monde de la production musical. 
Le format conteneur **DSD Stream File** mis au point par SONY apparait en 2005, son extension de fichier .dsf et est présent sur les SA-CD . Il est très similaire au précédant mais inclue différentes métadonnées comme par exemples les jaquettes et supporte la norme ID3v2.

Le format DSDIFF est en théorie propriétaire car développé par des entreprises privées.

## Sociabilité
Le format DSDIFF est géré par les logiciels et matériels audiovisuels. Il est utilisé pour la production musicale et l’archivage du son, qu'il soit nativement numérique ou numérisé.

L'emploi du format DSDIFF peut être fait sur des système d'exploitation Windows, Mac et Linux

## Relations à d’autres formats
Le DSD Interchange File Format est une spécialisation du format [_Interchange File Format_](https://fr.wikipedia.org/wiki/Interchange_file_format).

Afin de permettre l'édition et le mastering, le signal DSD doit être temporairement converti en [DXD](https://fr.wikipedia.org/wiki/Digital_eXtreme_Definition) pour être traité.

## Contenu

Le DSD utilise une technique de numérisation Sigma-Delta à très haute fréquence d’échantillonnage. Le DSD64 pour 64 fs (« fs » signifiant Frequency Sampling et 1 fs = échantillonnage CD-audio = 44100 Hz). L’échantillonnage d’un SA-CD est donc de 2 822 400 bits par seconde, et quantifié sur 1 bit unique, ce qui offre une bande passante allant jusqu’à 80 kHz voire 100 kHz et une plage dynamique de 120 dB.

Il existe plusieurs "qualités" de DSD. Le **DSD64** est le plus ancien et est utilisé dans le SACD, puis est apparu le **DSD128** ou double-rate DSD, le **DSD256** ou quad-rate DSD, le **DSD512** ou octuple-rate DSD et le **DSD1024**. Leurs noms correspondent respectivement à 64 fois, 128 fois, 256 fois, 512 et 1024 fois la fréquence utilisée pour le CD-audio, avec réciproquement des fréquences d’échantillonnage de 2,8 MHz, 5,6 MHz, 11,2 MHz, 22,57 MHz et 45,158 MHz.

Le DSD peut contenir des informations audio numériques non-compressées (DSD) ou compressées sans perte appelée Direct Stream Transfer (DST) et fournir de 2 à 6 canaux (stéréo et/ou signal multicanal).

## Organisme de maintenance et documentation de référence
La documentation du format DSDIFF est accessible via les documents suivants :
* [_Direct Stream Digital Interchange File Format , DSDIFF Version 1.5 - PHILIPS_](https://dsd-guide.com/sites/default/files/white-papers/DSDIFF_1.5_Spec.pdf) ;
* [_Recommended usage of DSDIFF version 1.5 - PHILIPS_](https://www.sonicstudio.com/pdf/dsd/DSDIFF_1.5_RecommendedUsage.pdf) ;
* [_Direct Stream Digital Stream File , DSDSF - SONY_](https://dsd-guide.com/sites/default/files/white-papers/DSFFileFormatSpec_E.pdf) ;
* [_DSD Disc Format Specification , SACD - SONY_](https://dsd-guide.com/sites/default/files/white-papers/DSDDiscFormatSpecs.pdf) ;
* [_Super Audio CD System Description, part 1: Physical Specification_](https://archive.org/details/super-audio-cd-system-description/SACDspecP1phy_200%20contents/page/n3/mode/2up)
* [_Super Audio CD System Description, part 2: Audio Specification_](https://archive.org/details/super-audio-cd-system-description/SACDspecP2audio_200%20contents/)
* [_Super Audio CD System Description, part 3: Copy-protection Specification_](https://archive.org/details/super-audio-cd-system-description/SACDspecP3copy_210_content/)

## Identifiants
|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q1227499](https://www.wikidata.org/wiki/Q1227499) pour DSD   |
|   Bibliothèque du Congrès  |    [fdd000245](https://www.loc.gov/preservation/digital/formats/fdd/fdd000245.shtml) pour le format de fichier DSDIFF<br>[fdd000230](https://www.loc.gov/preservation/digital/formats/fdd/fdd000230.shtml) pour le codec DSD  |
| PRONOM        |    |
| Just Solve the File Format Problem      |   [DSD](http://fileformats.archiveteam.org/wiki/DSD)     |
## Caractéristiques techniques

Les fichiers DSDIFF sont d'une taille importante. Le format est donc particulièrement adapté dans les cas où l'espace de stockage n'est pas contraint et ou l’objectif est de conserver un signal de très haute qualité et très peu manipulé. Une méthode de compression sans perte, [DST](https://fr.wikipedia.org/wiki/Direct_Stream_Digital#Technologie_de_compression_sans_pertes_:_le_DST), est utilisée afin de réduire par un facteur 2 ou 3 le poids du signal DSD.
 
Par ailleurs, il est à noter que le signal DSD est plus difficilement manipulable, en ce qui concerne des traitements audionumériques de postproduction. Ces opérations nécessitent le plus souvent une opération de conversion en LPCM aux formats DXD ou WAVE.

## Métadonnées internes

Le format WAVE peut embarquer divers métadonnées internes selon le formalisme DSDIFF Version 1.5.


## Outils

L'outil d'analyse et d'extraction de métadonnées techniques pour la BnF est [`MediaInfo`](https://mediaarea.net/fr/MediaInfo), qui dispose d'une sortie native dans le format de métadonnées de caractérisation préféré par la BnF, MPEG-7.

## Usage ou présence dans les collections de la BnF

En 2018, une opération exceptionnelle de numérisation de bandes « master » audio analogiques originales et de très grandes qualités ont conduit à l’utilisation du format DSD256. Dans le même temps, une conversion en  WAVE (PCM - 24 bits - 96 kHz) a été réalisée pour des besoins de consultation et de facilité de postproduction.

Par ailleurs sont présents dans les collections des supports SA-CD édités et entrés par dépôt légal. Pour le moment, seul la couche « CD » a été recopiée (PCM - 16 bits - 44,1 kHz) et sauvegardée au format WAVE.
