# DSD ![Statut](https://img.shields.io/badge/-à_valider-blue)

## Description
Cette fiche décrit à la fois :
* le format de flux audio DSD (_Direct Stream Digital_) et sa variante compressée, DST (_Direct Stream Transfer_) ;
* le format de fichier conteneur DSDIFF (_DSD Interchange File Format_) ;
* le format de fichier conteneur DSF (_DSD Stream File_).

Le **DSD** est une marque et un procédé de stockage numérique des signaux audio commercialisé par Philips et Sony à partir de 1999. Il est utilisé sur les [Super Audio CD (SA-CD)](https://fr.wikipedia.org/wiki/Super_Audio_CD) et dans le monde de la production, de l'archivage et de l'édition audio dématérialisée de très haute qualité. Développé par des entreprises privées, le format est propriétaire (**CPO-LIB**) mais sa spécification est publiée par Philips (**CPO-DOC**). Le DSD utilise une méthode d'encodage des signaux analogiques en signaux numériques appelée [modulation Sigma Delta (SDM)](https://fr.wikipedia.org/wiki/Convertisseur_analogique-num%C3%A9rique#Convertisseur_Sigma_Delta) sur un bit à une fréquence très élevée, concurrente de la méthode PCM (_Pulse-code modulation_).

Le format conteneur **DSDIFF** (_Direct Stream Digital Interchange File Format_, extension : `.dff`), mis au point par Philips en 2000, est utilisé dans le monde de la production musicale. Le format conteneur **DSF** (_DSD Stream File_, extension : `.dsf`) mis au point par Sony apparaît en 2005. Il est très similaire au précédent mais est optimisé pour l'échange par _streaming_ et inclut des métadonnées au format ID3v2 permettant notamment d'embarquer des visuels.

## Sociabilité

Originellement conçu pour encoder du son sur le Super Audio CD (SA-CD), le DSD était dans la décennie 2000 échangé dans un conteneur DSDIFF exclusivement à l'étape de production. Il est désormais également utilisé pour l'échange de son nativement dématérialisé, souvent embarqué dans un conteneur DSF. Malgré l'élargissement de ces usages, le format reste relativement spécialisé et est destiné aux professionnels ou aux audiophiles.

## Relations à d’autres formats
Les formats conteneurs DSDIFF et DSF sont inspirés du format [_Interchange File Format_](https://fr.wikipedia.org/wiki/Interchange_file_format), dont ils héritent la structure en `chunk` mais sans les limites de taille.

Afin de permettre l'édition et le mastering, le signal DSD doit être converti en [DXD (_Digital eXtreme Definition_)](https://fr.wikipedia.org/wiki/Digital_eXtreme_Definition) pour être traité. Le DXD est un format contenant un flux audio PCM à une profondeur de 24 bits et à une fréquence d'échantillonnage de 352,8 kHz.

## Versions

Les versions actuelles des formats sont les suivantes (**CPO-STA**) :
* DSD : version 2.0, stabilisée depuis mars 2004;
* DSDIFF : version 1.5, stabilisée depuis 2004 ;
* DSF : version 1.1, stabilisée depuis novembre 2005.

## Contenu

Le DSD utilise une technique de numérisation Sigma-Delta à très haute fréquence d’échantillonnage. Le DSD64 pour 64 fs (« fs » signifiant _Frequency Sampling_ et 1 fs = échantillonnage CD-audio = 44100 Hz). L’échantillonnage d’un SA-CD est donc de 2 822 400 bits par seconde, et quantifié sur un bit unique, ce qui offre une bande passante allant jusqu’à 80 kHz voire 100 kHz et une plage dynamique de 120 dB.

La fréquence d'échantillonnage du DSD peut varier. Le **DSD64** est le plus ancien et est utilisé dans le SA-CD, puis est apparu le **DSD128** ou double-rate DSD, le **DSD256** ou quad-rate DSD, le **DSD512** ou octuple-rate DSD et le **DSD1024**. Leurs noms correspondent respectivement à 64 fois, 128 fois, 256 fois, 512 et 1024 fois la fréquence utilisée pour le CD-audio, avec respectivement des fréquences d’échantillonnage de 2,8 MHz, 5,6 MHz, 11,2 MHz, 22,57 MHz et 45,158 MHz.

Les conteneurs DSDIFF et DSF sont conçus pour embarquer de 1 à 6 canaux (stéréo ou 5.1 le plus souvent).

Le format de flux audio DSD est non compressé. Une variante compressée sans perte, décrite dans les mêmes spécifications que le DSD sous le nom [DST (_Direct Stream Transfer_)](https://fr.wikipedia.org/wiki/Direct_Stream_Digital#Technologie_de_compression_sans_pertes_:_le_DST), permet de réduire de 50 à 70% la taille du flux.

_A revoir : la compression DST est obligatoire pour le multicanal et optionnelle pour le stéréo. Revoir l'ensemble de la fiche avec cette information._

## Organisme de maintenance et documentation de référence
La documentation de référence sur les formats utilisant DSD est maintenue par les entreprises Philips et Sony. La spécification IFF, développée initialement par _Electronic Arts_, est diffusée par différentes tierces personnes.
* Spécification du DSD dans un SA-CD : [_Super Audio CD System Description, part 2: Audio Specification_](https://archive.org/details/super-audio-cd-system-description/SACDspecP2audio_200%20contents/) ;
* Spécification du DSDIFF : [_Direct Stream Digital Interchange File Format, DSDIFF Version 1.5 - PHILIPS_](https://dsd-guide.com/sites/default/files/white-papers/DSDIFF_1.5_Spec.pdf) ;
* Spécification du DSF : [_DSF File Format Specification_, Sony, v. 1.01](https://dsd-guide.com/sites/default/files/white-papers/DSFFileFormatSpec_E.pdf) ;
* [_Recommended usage of DSDIFF version 1.5 - PHILIPS_](https://www.sonicstudio.com/pdf/dsd/DSDIFF_1.5_RecommendedUsage.pdf) ;
* Spécification du format conteneur générique IFF : [_"EA IFF 85" Standard for Interchange Format Files_](https://www.martinreddy.net/gfx/2d/IFF.txt).

## Identifiants

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q1227499](https://www.wikidata.org/wiki/Q1227499) pour DSD   |
|   Bibliothèque du Congrès  |    [fdd000245](https://www.loc.gov/preservation/digital/formats/fdd/fdd000245.shtml) pour le format de fichier DSDIFF<br>[fdd000230](https://www.loc.gov/preservation/digital/formats/fdd/fdd000230.shtml) pour le format de flux audio DSD  |
| PRONOM        |    |
| Just Solve the File Format Problem      |   [DSD](http://fileformats.archiveteam.org/wiki/DSD)     |
## Caractéristiques techniques

Les fichiers DSDIFF sont d'une taille importante, même comparés à leur équivalent en WAVE non compressé « HD ». Le format est donc particulièrement adapté dans les cas où l'espace de stockage n'est pas contraint (**CPO-COM**) et où l’objectif est de conserver un signal de très haute qualité et très proche d'un éventuel original analogique.

Par ailleurs, il est à noter que le signal DSD est plus difficilement manipulable, en ce qui concerne des traitements audionumériques de postproduction. Ces opérations nécessitent le plus souvent une opération de conversion en PCM dans des formats conteneurs DXD ou WAVE. _Revérifier : le DXD semble être un conteneur très proche du RIFF/WAVE avec un signal audio PCM à la fréquence / profondeur définie._

Comme la plupart des formats destinés à être échangés, le flux audio DSD compressé (DST) comprend un mécanisme interne de contrôle d'intégrité sous la forme d'une empreinte CRC par _frame_ (**CPO-ROB**).
 
Pour permettre l'interopérabilité entre les différents _systèmes de fichiers_ qui peuvent imposés des limites de taille (par exemple les systèmes de fichiers FAT32 ou HFS limitent la taille unitaire de chaque fichier à un maximum de 4Gio), le format conteneur DSDIFF prévoit un mécanisme de fichiers complémentaires  repérables à leur extension qui comprend un numéro séquentiel : le premier aura pour extension « .df1 », le second « .df2 », etc. (**CPO-AUT**)

## Métadonnées internes

Le format conteneur DSDIFF prévoit deux éléments de métadonnées internes (_Artist_ et _Title_). ~~En outre, comme tout format basé sur le standard IFF, il peut embarquer des métadonnées internes basiques dans un _chunk_ `info`, comme le format [WAVE](WAVE). Néanmoins, il ne s'agit pas d'une pratique courante et les fichiers DFF comportant des métadonnées internes sont rares~~. En outre, la spécification DFF prévoit que les quelques métadonnées internes, en particulier les marqueurs indiquant des points d'attention dans le flux audio (début et fin de plage, par exemple) puissent être échangés séparément du flux audio afin de faciliter la mise à jour. Ces fichiers DFF ne comportant pas de flux audio sont appelés _Time Files_ et identifiés par leur extension « .dft ».

Le format conteneur DSF, en revanche, est conçu pour embarquer des métadonnées internes au format ID3v2.

## Outils

L'outil d'analyse et d'extraction de métadonnées techniques pour la BnF est [`MediaInfo`](https://mediaarea.net/fr/MediaInfo), qui dispose d'une sortie native dans le format de métadonnées de caractérisation préféré par la BnF, MPEG-7.

## Usage ou présence dans les collections de la BnF

En 2018, une opération exceptionnelle de numérisation de bandes « master » audio analogiques originales et de très grande qualité ont conduit à l’utilisation du format DSD256. Dans le même temps, une conversion en WAVE (PCM - 24 bits - 96 kHz) a été réalisée pour des besoins de consultation et de facilité de postproduction.

Par ailleurs sont présents dans les collections des supports SA-CD édités et entrés par dépôt légal. Pour le moment, seule la couche « CD » a été recopiée (PCM - 16 bits - 44,1 kHz) et sauvegardée au format WAVE.