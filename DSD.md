# DSD ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description
Le **DSD** (Direct Stream Digital) est une marque et un procédé de stockage des signaux audio numérique, inventé par Philips et Sony en 1999. Il est utilisé sur les Super Audio CD (SA-CD) et dans le monde de la production, de l'archivage et de l'édition audio dématérialisée de très haute qualité.

Le DSD utilise la méthode d'encodage des signaux analogiques en signaux numériques appelée modulation Sigma Delta (SDM) sur un bit à un fréquence très élevée. La conversion du signal audio est basé sur le principe de modulation par densité d'impulsions (PDM) et le signal est stocké sous forme de données audio numériques en delta-sigma, une séquence de valeurs binaires uniques à des fréquences très élevées.

Il existe plusieurs "qualités" de DSD. Le DSD64 est le plus ancien et est utilisé dans le SACD, puis est apparu le DSD128 ou double-rate DSD, le DSD256 ou quad-rate DSD, le DSD512 ou octuple-rate DSD et le DSD1024. Leurs noms correspondent respectivement à 64 fois, 128 fois, 256 fois, 512 et 1024 fois la fréquence utilisé pour CD-audio, avec réciproquement des fréquences d’échantillonnage de 2,8 MHz, 5,6 MHz, 11,2 MHz, 22,57 MHz et 45.158 MHz.

Le premier support d'édition DSD stéréo et multicanal est le Super Audio CD (SA-CD) développé par SONY et PHILIPS et est documenté dans le Scarlet Book de 1999. 
Le format conteneur de fichier d'enregistrement et d'échange est le **DSDIFF** (Direct Stream Digital Interchange File Format), son extension de fichier .dff et est utilisé dans le monde de la production musical. 
Le format conteneur **DSD Stream File** mis au point par SONY apparait en 2005, son extension de fichier .dsf et est présent sur les SA-CD . Il est très similaire au précédant mais inclue différentes métadonnées comme par exemples les jaquettes et supporte la norme ID3v2.

Le format DSDIFF est conforme, autant que possible, aux principes de l'AIFF (Audio Interchange File Format) et l'[EA-IFF](https://www.loc.gov/preservation/digital/formats/fdd/fdd000115.shtml) (Electronics Arts Interchange File Format) à l'exception du fait qu'un seul FORM chunk est autorisé.

Le format DSDIFF est en théorie propriétaire car développé par des entreprises privées.

## Sociabilité
Le format DSDIFF est géré par les logiciels et matériels audiovisuels. Il est utilisé pour la production musicale et l’archivage du son, qu'il soit nativement numérique ou numérisé.

L'emploi du format DSDIFF peut être fait sur des système d'exploitation Windows, Mac et Linux

## Relations à d’autres formats

## Contenu

Le DSD utilise une technique de numérisation Sigma-Delta à très haute fréquence d’échantillonnage. Le DSD64 pour 64 fs (« fs » signifiant Frequency Sampling et 1 fs = échantillonnage CD-audio = 44100 Hz). L’échantillonnage d’un SA-CD est donc de 2 822 400 bits par seconde, et quantifié sur 1 bit unique, ce qui offre une bande passante allant jusqu’à 80 kHz voire 100 kHz et une plage dynamique de 120 dB.

Il existe plusieurs "qualités" de DSD. Le **DSD64** est le plus ancien et est utilisé dans le SACD, puis est apparu le **DSD128** ou double-rate DSD, le **DSD256** ou quad-rate DSD, le **DSD512** ou octuple-rate DSD et le **DSD1024**. Leurs noms correspondent respectivement à 64 fois, 128 fois, 256 fois, 512 et 1024 fois la fréquence utilisé pour CD-audio, avec réciproquement des fréquences d’échantillonnage de 2,8 MHz, 5,6 MHz, 11,2 MHz, 22,57 MHz et 45.158 MHz.


Le DSD peut contenir des informations audio numériques non-compressées (DSD) ou compressées sans perte appelée Direct Stream Transfer (DST) et fournir de 1 à 6 canaux (multicanal).


## Organisme de maintenance et documentation de référence
La documentation du format DSDIFF est accessible via les documents suivants :
* [_Direct Stream Digital Interchange File Format , DSDIFF Version 1.5 - PHILIPS_](https://dsd-guide.com/sites/default/files/white-papers/DSDIFF_1.5_Spec.pdf) ;
* [_Direct Stream Digital Stream File , DSDSF - SONY_](https://dsd-guide.com/sites/default/files/white-papers/DSFFileFormatSpec_E.pdf) ;
* [_DSD Disc Format Specification , SACD - SONY_](https://dsd-guide.com/sites/default/files/white-papers/DSDDiscFormatSpecs.pdf) ;

## Identifiants
|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q1227499](https://www.wikidata.org/wiki/Q1227499) pour DSD   |
|   Bibliothèque du Congrès  |    [fdd000245](https://www.loc.gov/preservation/digital/formats/fdd/fdd000245.shtml) pour le format de fichier DSDIFF<br>[fdd000230](https://www.loc.gov/preservation/digital/formats/fdd/fdd000230.shtml) pour le codec DSD  |
| PRONOM        |    |
| Just Solve the File Format Problem      |   [DSD](http://fileformats.archiveteam.org/wiki/DSD)     |
## Caractéristiques techniques

**A reprendre**

Le flux audio PCM étant non compressé, les fichiers RIFF/WAVE sont d'une taille conséquente. Le format est donc particulièrement adapté dans les cas où l'espace de stockage n'est pas contraint et où, pour des besoins d'édition audio par exemple, les processus de compression / décompression sont problématiques.

Le format WAVE contenant un flux non compressé PCM est le format audio le plus simple (CPO-SIM), et un des plus stables (CPO-STA). Il est également assez robuste, la plupart des lecteurs étant capables de restituer un flux audio partiellement altéré. Néanmoins,  contrairement aux formats destinés à être diffusés en _streaming_ comme [MP3](MP3) et [FLAC](FLAC), il ne permet pas d'embarquer des empreintes numériques internes (CPO-ROB).
## Métadonnées internes

**A reprendre**

Le format WAVE peut embarquer des métadonnées internes selon le formalisme [RIFF tags](https://exiftool.org/TagNames/RIFF.html).

La _Federal Agencies Digitization Guidelines Initiative_ produit une [recommandation](http://www.digitizationguidelines.gov/audio-visual/documents/BWF_Embed_Guideline_v3_2021.pdf) visant à insérer des métadonnées minimales d'identification dans les fichiers WAVE issus d'une numérisation. Le sous-ensemble des RIFF tags défini par ces recommandations est éditable par l'outil [`BWF MetaEdit`](https://mediaarea.net/BWFMetaEdit). Cette recommandation, dans sa version 3 _draft_ au 22 avril 2021, présente des bonnes pratiques pour indiquer des points d'intérêt spécifiques (_cue points_) dans le flux audio, en utilisant les _chunks_ `cue ` et `adtl` (_associated data list_). Ces points peuvent être utilisés pour associer des métadonnées à une partie du flux ; ni la norme ni la recommandation ne limitent le type des métadonnées qui peuvent être ainsi insérées (techniques, comme une erreur de lecture du support original, ou descriptives, comme un changement d'orateur).

Le format étant extensible, il arrive parfois que l'on trouve également des _chunks_ comportant des métadonnées internes aux formats ID3 ou XMP.
## Outils

**A reprendre**

L'outil d'analyse et d'extraction de métadonnées techniques pour la BnF est [`MediaInfo`](https://mediaarea.net/fr/MediaInfo), qui dispose d'une sortie native dans le format de métadonnées de caractérisation préféré par la BnF, MPEG-7.

Le [module WAVE du logiciel `JHOVE`](http://jhove.openpreservation.org/modules/wave/) permet de valider la conformité de la structure des fichiers RIFF/WAVE au regard des spécifications du format. Il est conseillé d'utiliser des versions du logiciel postérieures à la version 1.20, version à partir de laquelle il est capable d'identifier des fichiers WAVE tronqués. Le module est également capable de repérer des _chunks_ dont le type lui est inconnu. Néanmoins, le module ne contrôle pas le flux audio ; si ce dernier a été corrompu, JHOVE ne le signalera pas.

Plusieurs initiatives comme [_Lossless Audio Checker_](http://losslessaudiochecker.com/) visent à élaborer des outils capables d'analyser si un flux dans un codec audio sans perte n'a effectivement pas subi d'opérations de sur-échantillonnage (_upsampling_) d'interpolation ou de conversion depuis un flux compressé. Ces outils sont pour la plupart encore à un stade de développement bêta.

## Usage ou présence dans les collections de la BnF

**A reprendre**

La migration de supports opérée par la BnF ou par des prestataires sur les CD audio (pressés) et les CD-R reçus par dépôt légal est à l'origine d’un très grand nombre de fichiers WAVE conservés par la BnF. D’autres fichiers de ce type peuvent aussi avoir été reçus en dépôt légal sous forme nativement dématérialisée.

La première campagne de numérisation du plan de sauvegarde de la BnF débuté en 1997 était conservée sur CD-R (Gold). L’ensemble de ces documents numérisés au format « CD » (PCM - 16 bits - 44,1 kHz) a été par la suite transféré au format WAVE et stocké sur cartouches LTO.

Des fonds originaux de la BnF d’enregistrements musicaux, collectes, conférences et entretiens ont été enregistrés au format WAVE. Ils peuvent être issus de numérisation ou de recopie de supports numériques, comme par exemple de cassettes R-DAT.

Depuis 2009, l’ensemble des fichiers audio de numérisation patrimoniale sont au format WAVE (PCM - 24 bits - 96 kHz). Pour des enregistrements de longue durée, les fichiers sont au format WAVE RF64. Pour des enregistrements devant conserver des informations de synchronisation par _timecode_, le format de fichier BWF a été retenu.