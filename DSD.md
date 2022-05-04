# DSD ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description
Le DSD (Direct Stream Digital) est une marque et un procédé de stockage des signaux audio numérique, inventé par Philips et Sony en 1999. Il est utilisé sur les Super Audio CD (SACD), certain Blu-ray audio et dans le monde de la production, de l'archivage et de l'édition audio dématérialisée de très haute qualité.

Le DSD utilise la méthode d'encodage des signaux analogiques en signaux numériques appelée modulation Sigma Delta (SDM) sur un bit à un fréquence très élevée. La conversion du signal audio est basé sur le principe de modulation par densité d'impulsions (PDM) et le signal est stocké sous forme de données audio numériques en delta-sigma, une séquence de valeurs binaires uniques à des fréquences très élevées.

Il existe plusieurs "qualités" de DSD. Le DSD64 est le plus ancien et est utilisé dans le SACD, puis est apparu le DSD128 ou double-rate DSD, le DSD256 ou quad-rate DSD, le DSD512 ou octuple-rate DSD et le DSD1024. Leurs noms correspondent respectivement à 64 fois, 128 fois, 256 fois, 512 et 1024 fois la fréquence utilisé pour CD-audio, avec réciproquement des fréquences d’échantillonnage de 2,8 MHz, 5,6 MHz, 11,2 MHz, 22,57 MHz et 45.158 MHz.

Le premier support d'édition DSD stéréo et multicanal est le Super Audio CD (SACD) développé par SONY et PHILIPS et est documenté dans le Scarlet Book de 1999. 
Le format de fichier d'enregistrement et d'échange est le DSDIFF (Direct Stream Digital Interchange File Format) et est utilisé dans le monde de la production musical. Le format DSD Stream File mis au point par SONY apparait en 2005 et est présent sur les SACD . Il est très similaire au précédant mais inclue différentes métadonnées comme par exemples les jaquettes et supporte la norme ID3v2.


Le format WAVE (_Waveform Audio File Format_) dit également « WAV » en raison de son extension de fichier .wav est un format conteneur mis au point par Microsoft et IBM en 1991 afin de transporter des flux audio. Le format WAVE est construit conformément à la structure [_Resource Interchange File Format_](https://fr.wikipedia.org/wiki/Resource_Interchange_File_Format), c'est pourquoi on parle aussi parfois de « RIFF/WAVE ».

Le format WAVE est en théorie propriétaire car développé par des entreprises privées. En réalité, ce format et ses dérivés (WAVE RF64 et BWF notamment), eux totalement libres car maintenus par [l'EBU (_Eureopean Broadcast Union_)](https://www.ebu.ch/home), ne connaissent aucune restriction d'utilisation : leurs spécifications sont publiées (CPO-DOC) et aucun brevet ne porte sur eux (CPO-LIB).
## Sociabilité
Le format WAVE est très largement géré par les logiciels et matériels audiovisuels. Il est devenu un standard _de facto_ et demeure aujourd'hui encore le format de prédilection pour la production musicale et audiovisuelle _broadcast_ et l’archivage du son, qu'il soit nativement numérique ou numérisé (voir les [Recommandations pour la production et la conservation des objets audionumériques produites par l'IASA TC-04](https://www.iasa-web.org/tc04-fr/2-cl%C3%A9s-du-num%C3%A9rique-principes)).

L'emploi du format WAVE a été conçu pour le système d'exploitation Windows et est supporté par Linux ; son équivalent pour les systèmes d'exploitation Apple est l'[AIFF (non compressé) / AIFC (compressé)](https://fr.wikipedia.org/wiki/Audio_Interchange_File_Format).

## Relations à d’autres formats
**[BWF (_Broadcast Wave Format_)](BWF)** : [l'EBU](https://www.ebu.ch/home) a standardisé une extension du format WAVE qui lui ajoute un nouveau _chunk_ (bloc) de données permettant de renseigner des métadonnées utiles à la production _broadcast_ comme le _timecode_, la localisation, ou encore l'ajout de remarques sur la qualité de prise de son.

**WAVE RF64**, également nommé MBWF : le format WAVE (et le BWF) est limité à une taille de fichier de 4 Gio, ce qui peut être problématique dans certains domaines. Cette limite a été repoussée à 16 Eio avec le format WAVE RF64 (ou MBWF). Ce format, bien que reposant sur le format WAVE, n'est cependant pas rétro-compatible et nécessite par conséquent un lecteur adapté.

**Sony WAVE64** : le nom parfois utilisé de [« WAVE64 »](http://fileformats.archiveteam.org/wiki/Sony_Wave64) désigne une variante __propriétaire__ de WAVE développée par Sony.
## Contenu
Le plus souvent, le format WAVE embarque des flux audio PCM (_pulse-code modulation_) sans perte, mais il peut aussi contenir des flux audio compressés (avec perte) de type [MP3](MP3), [AC-3](https://fr.wikipedia.org/wiki/Dolby_Digital), [MQA](https://www.mqa.co.uk/), [ATRAC](https://fr.wikipedia.org/wiki/Adaptive_Transform_Acoustic_Coding) ou [ADPCM](https://fr.wikipedia.org/wiki/Adaptive_Differential_Pulse_Code_Modulation). L'utilisation d'un conteneur WAVE pour transporter un flux audio compressé est néanmoins déconseillée : outre que le conteneur n'est pas particulièrement adapté à cette utilisation, elle peut induire en erreur l'utilisateur sur la nature du flux contenu.

Les données audio PCM ont une profondeur d’échantillonnage de 4 à 32 bits. Les caractéristiques du flux PCM les plus courantes sont 16 bits / 44,1 kHz (qualité CD) et 24 bits / 88,2, 96 ou 192 kHz (haute qualité).

Jusqu'à Windows 2000, le format WAVE pouvait comprendre des données audio sur un ou deux canaux. À partir de Windows 2000 et sa version _WAVE Format Extensible_, le format supporte le multi-canal (et en particulier la présence de deux « pistes » audio alternatives, l'une stéréo, l'autre _surround_).

Le format WAVE peut également embarquer des flux PCM « très haute définition » avec une profondeur d'échantillonnage sur 24 bits et des fréquences d’échantillonnage de 352,8 kHz à 384 kHz. Ce type de flux audio, nommé DXD, est souvent utilisé dans les étapes intermédiaires de production de fichiers [DSD](DSD).

Le format WAVE reposant sur RIFF, qui a une structure extensible, il peut être enrichi de _chunks_ comportant des données ou des métadonnées de nature très différente, éventuellement propriétaires. Ces données ne sont pas supportées par tous les lecteurs et outils de manipulation, mais elles ne compromettent généralement pas la lecture du flux audio.
## Organisme de maintenance et documentation de référence
La documentation du format DSDIFF est accessible via les documents suivants :
* [_Direct Stream Digital Interchange File Format , DSDIFF Version 1.5 - PHILIPS_](https://dsd-guide.com/sites/default/files/white-papers/DSDIFF_1.5_Spec.pdf) ;
* [_Direct Stream Digital Stream File , DSDSF - SONY_](https://dsd-guide.com/sites/default/files/white-papers/DSFFileFormatSpec_E.pdf) ;
* [_DSD Disc Format Specification , SACD - SONY_](https://dsd-guide.com/sites/default/files/white-papers/DSDDiscFormatSpecs.pdf) ;


La _British Library_ a réalisé [une évaluation de ce format](https://wiki.dpconline.org/images/4/46/WAV_Assessment_v1.0.pdf) pour la préservation à long terme.
## Identifiants
|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q1227499](https://www.wikidata.org/wiki/Q1227499) pour DSD   |
|   Bibliothèque du Congrès  |    [fdd000245](https://www.loc.gov/preservation/digital/formats/fdd/fdd000245.shtml) pour le format de fichier DSDIFF<br>[fdd000230](https://www.loc.gov/preservation/digital/formats/fdd/fdd000230.shtml) pour le codec DSD  |
| PRONOM        |    |
| Just Solve the File Format Problem      |   [DSD](http://fileformats.archiveteam.org/wiki/DSD)     |
## Caractéristiques techniques
Le flux audio PCM étant non compressé, les fichiers RIFF/WAVE sont d'une taille conséquente. Le format est donc particulièrement adapté dans les cas où l'espace de stockage n'est pas contraint et où, pour des besoins d'édition audio par exemple, les processus de compression / décompression sont problématiques.

Le format WAVE contenant un flux non compressé PCM est le format audio le plus simple (CPO-SIM), et un des plus stables (CPO-STA). Il est également assez robuste, la plupart des lecteurs étant capables de restituer un flux audio partiellement altéré. Néanmoins,  contrairement aux formats destinés à être diffusés en _streaming_ comme [MP3](MP3) et [FLAC](FLAC), il ne permet pas d'embarquer des empreintes numériques internes (CPO-ROB).
## Métadonnées internes
Le format WAVE peut embarquer des métadonnées internes selon le formalisme [RIFF tags](https://exiftool.org/TagNames/RIFF.html).

La _Federal Agencies Digitization Guidelines Initiative_ produit une [recommandation](http://www.digitizationguidelines.gov/audio-visual/documents/BWF_Embed_Guideline_v3_2021.pdf) visant à insérer des métadonnées minimales d'identification dans les fichiers WAVE issus d'une numérisation. Le sous-ensemble des RIFF tags défini par ces recommandations est éditable par l'outil [`BWF MetaEdit`](https://mediaarea.net/BWFMetaEdit). Cette recommandation, dans sa version 3 _draft_ au 22 avril 2021, présente des bonnes pratiques pour indiquer des points d'intérêt spécifiques (_cue points_) dans le flux audio, en utilisant les _chunks_ `cue ` et `adtl` (_associated data list_). Ces points peuvent être utilisés pour associer des métadonnées à une partie du flux ; ni la norme ni la recommandation ne limitent le type des métadonnées qui peuvent être ainsi insérées (techniques, comme une erreur de lecture du support original, ou descriptives, comme un changement d'orateur).

Le format étant extensible, il arrive parfois que l'on trouve également des _chunks_ comportant des métadonnées internes aux formats ID3 ou XMP.
## Outils
L'outil d'analyse et d'extraction de métadonnées techniques pour la BnF est [`MediaInfo`](https://mediaarea.net/fr/MediaInfo), qui dispose d'une sortie native dans le format de métadonnées de caractérisation préféré par la BnF, MPEG-7.

Le [module WAVE du logiciel `JHOVE`](http://jhove.openpreservation.org/modules/wave/) permet de valider la conformité de la structure des fichiers RIFF/WAVE au regard des spécifications du format. Il est conseillé d'utiliser des versions du logiciel postérieures à la version 1.20, version à partir de laquelle il est capable d'identifier des fichiers WAVE tronqués. Le module est également capable de repérer des _chunks_ dont le type lui est inconnu. Néanmoins, le module ne contrôle pas le flux audio ; si ce dernier a été corrompu, JHOVE ne le signalera pas.

Plusieurs initiatives comme [_Lossless Audio Checker_](http://losslessaudiochecker.com/) visent à élaborer des outils capables d'analyser si un flux dans un codec audio sans perte n'a effectivement pas subi d'opérations de sur-échantillonnage (_upsampling_) d'interpolation ou de conversion depuis un flux compressé. Ces outils sont pour la plupart encore à un stade de développement bêta.
## Usage ou présence dans les collections de la BnF
La migration de supports opérée par la BnF ou par des prestataires sur les CD audio (pressés) et les CD-R reçus par dépôt légal est à l'origine d’un très grand nombre de fichiers WAVE conservés par la BnF. D’autres fichiers de ce type peuvent aussi avoir été reçus en dépôt légal sous forme nativement dématérialisée.

La première campagne de numérisation du plan de sauvegarde de la BnF débuté en 1997 était conservée sur CD-R (Gold). L’ensemble de ces documents numérisés au format « CD » (PCM - 16 bits - 44,1 kHz) a été par la suite transféré au format WAVE et stocké sur cartouches LTO.

Des fonds originaux de la BnF d’enregistrements musicaux, collectes, conférences et entretiens ont été enregistrés au format WAVE. Ils peuvent être issus de numérisation ou de recopie de supports numériques, comme par exemple de cassettes R-DAT.

Depuis 2009, l’ensemble des fichiers audio de numérisation patrimoniale sont au format WAVE (PCM - 24 bits - 96 kHz). Pour des enregistrements de longue durée, les fichiers sont au format WAVE RF64. Pour des enregistrements devant conserver des informations de synchronisation par _timecode_, le format de fichier BWF a été retenu.