# WAVE / WAVE RF64 ![Statut](https://img.shields.io/badge/-à_valider-blue)

## Description
Le format WAVE (_Waveform Audio File Format_) dit également « WAV » en raison de son extension de fichier .wav est un format conteneur mis au point par Microsoft et IBM en 1991 afin de transporter des flux audio. Le format WAVE est construit conformément à la structure [_Resource Interchange File Format_](https://fr.wikipedia.org/wiki/Resource_Interchange_File_Format), c'est pourquoi on parle aussi parfois de « RIFF/WAVE ».
## Sociabilité
Le format WAVE est très largement géré par les logiciels et matériels audiovisuels. Il est devenu un standard de facto et demeure aujourd'hui encore le format de prédilection pour la production musicale et audiovisuelle _broadcast_ et l’archivage du son (voir les [Recommandations pour la production et la conservation des objets audionumériques produites par l'IASA TC-04](https://www.iasa-web.org/tc04-fr/2-cl%C3%A9s-du-num%C3%A9rique-principes)).

L'emploi du format WAV a été conçu pour le système d'exploitation Windows et est supporté par Linux ; son équivalent pour les systèmes d'exploitation Apple est l'[AIFF (non compressé) / AIFC (compressé)](https://fr.wikipedia.org/wiki/Audio_Interchange_File_Format).

## Relations à d’autres formats
**WAVE RF64** : le format WAVE est limité à une taille de fichier de 4 Gio, ce qui peut être problématique dans certains domaines. Cette limite a été repoussée à 16 Eio avec le format WAVE RF64. Le format RF64, bien que reposant sur le format WAVE, n'est cependant pas rétro-compatible et nécessite par conséquent un lecteur adapté.

**[BWF (_Broadcast Wave Format_)](BWF)** : [l'EBU (_Eureopean Broadcast Union_)](https://www.ebu.ch/home) a standardisé une extension du format WAVE qui lui ajoute plusieurs nouveaux blocs de données permettant de renseigner des métadonnées utiles à la production _broadcast_ comme le Time Code, la localisation, ou encore l'ajout de remarques sur la qualité de prise de son.

**Sony WAVE64** : le nom parfois utilisé de ["WAVE64"](http://fileformats.archiveteam.org/wiki/Sony_Wave64) désigne une variante __propriétaire__ de WAVE développée par Sony.
## Contenu
Le plus souvent, le format WAVE embarque des flux audio LPCM (_linear pulse-code modulation_) sans perte, mais il peut aussi contenir des flux audio compressés (avec perte) de type [MP3](MP3), [AC-3](https://fr.wikipedia.org/wiki/Dolby_Digital), [MQA](https://www.mqa.co.uk/), [ATRAC](https://fr.wikipedia.org/wiki/Adaptive_Transform_Acoustic_Coding) ou [ADPCM](https://fr.wikipedia.org/wiki/Adaptive_Differential_Pulse_Code_Modulation). L'utilisation d'un conteneur WAVE pour transporter un flux audio compressé est néanmoins déconseillée : outre que le conteneur n'est pas particulièrement adapté à cette utilisation, elle peut induire en erreur l'utilisateur sur la nature du flux contenu.

Les données audio LPCM ont une profondeur d’échantillonnage de 4 à 32 bits. Les caractéristiques du flux LPCM les plus courantes sont 16 bits / 44,1 kHz (qualité CD) et 24 bits / 88,2, 96 ou 192 kHz (haute qualité).

Le flux audio demandé par la Bnf dans ses marchés de numérisation est un flux LPCM avec une profondeur d'échantillonnage de 24 bits et une fréquence d'échantillonnage de 96 kHz.

Le format WAVE peut également embarquer des flux LPCM « très haute définition » avec une profondeur d'échantillonnage sur 24 bits et des fréquences d’échantillonnage de 352,8 kHz à 384 kHz. Ce type de flux audio, nommé DXD, est souvent utilisé dans les étapes intermédiaires de production de fichiers [DSD](DSD).
## Organisme de maintenance et documentation de référence
La documentation du format RIFF/WAVE est accessible via les documents suivants :
* Multimedia Programming Interface and Data Specifications 1.0 (voir pages 56-65). <http://www.tactilemedia.com/info/MCI_Control_Info.html>
* New Multimedia Data Types and Data Techniques (voir pages 12-22). <https://web.archive.org/web/20060216051416/https://www.microsoft.com/whdc/device/audio/multichaud.mspx>
* Multiple Channel Audio Data and WAVE Files. <http://www-mmsp.ece.mcgill.ca/Documents/AudioFormats/WAVE/WAVE.html>
* Sur le WAVE RF64 : _MBWF / RF64: An extended File Format for Audio_, spécification technique EBUTech 3306, Genève : EBU/UER, 2009. http://archive.wikiwix.com/cache/?url=https%3A%2F%2Ftech.ebu.ch%2Fdocs%2Ftech%2Ftech3306-2009.pdf
* Sur le WAVE RF64 : _Long-form file format for the international exchange of audio programme materials with metadata_, recommandation ITU-R BS.2088, International Telecommunications Union, 2019. https://www.itu.int/dms_pubrec/itu-r/rec/bs/R-REC-BS.2088-1-201910-I!!PDF-E.pdf

La _British Library_ a réalisé une évaluation de ce format pour la préservation à long terme, accessible sur https://wiki.dpconline.org/images/4/46/WAV_Assessment_v1.0.pdf.
## Identifiants
|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q217570](https://www.wikidata.org/wiki/Q217570) pour le format de fichier RIFF/WAVE<br>[Q3241497](https://www.wikidata.org/wiki/Q3241497) pour le codec LPCM<br>[Q3928266](https://www.wikidata.org/wiki/Q3928266) pour le format de fichier WAVE RF64    |
|   Bibliothèque du Congrès  |    [fdd000001](http://www.loc.gov/preservation/digital/formats/fdd/fdd000001.shtml) pour le format de fichier RIFF/WAVE<br>[fdd000011](http://www.loc.gov/preservation/digital/formats/fdd/fdd000011.shtml) pour le codec LPCM  |
| PRONOM        |   [fmt/6](https://www.nationalarchives.gov.uk/PRONOM/fmt/6)  pour le format RIFF/WAVE<br>[fmt/712](https://www.nationalarchives.gov.uk/PRONOM/fmt/712)  pour le format RF64   |
| Just Solve the File Format Problem      |   [WAVE](http://fileformats.archiveteam.org/wiki/WAVE)     |
## Caractéristiques techniques
Jusqu'à Windows 2000, le format WAVE pouvait comprendre des données audio sur 1 ou 2 canaux. A partir de Windows 2000, le format supporte le multi-canal.
## Métadonnées internes
Le format WAVE peut embarquer des métadonnées internes selon le formalisme [RIFF tags](https://exiftool.org/TagNames/RIFF.html).

La _Federal Agencies Digitization Guidelines Initiative_ produit une [recommandation](http://www.digitizationguidelines.gov/audio-visual/documents/Embed_Guideline_20120423.pdf) visant à insérer des métadonnées minimales d'identification dans les fichiers WAVE issus d'une numérisation. Le sous-ensemble des RIFF tags défini par ces recommandations est éditable par l'outil [`BWF MetaEdit`](https://mediaarea.net/BWFMetaEdit).
## Outils
L'outil [`MediaInfo`](https://mediaarea.net/fr/MediaInfo) permet d'analyser les fichiers WAVE et d'en extraire des métadonnées techniques.

Le [module WAVE du logiciel `JHOVE`](http://jhove.openpreservation.org/modules/wave/) permet de valider la conformité des fichiers RIFF/WAVE au regard des spécifications du format.
## Format de métadonnées de caractérisation
Le format MPEG-7 est le format de métadonnées techniques utilisé par la BnF pour le format WAVE. Il s'agit d'un des formats de sortie natifs de l'outil [`MediaInfo`](https://mediaarea.net/fr/MediaInfo).
### Usage ou présence dans les collections de la BnF
La migration de supports opérée par la BnF ou par des prestataires sur les CD-Audio (pressés) et les CD-R reçus par dépôt légal est à l'origine d’un très grand nombre de fichiers WAV conservés par la BnF. D’autres fichiers de ce type peuvent aussi provenir de dépôts légaux dématérialisés.

La première campagne de numérisation du plan de sauvegarde de la BnF débuté en 1997 était conservée sur CD-R (Gold). L’ensemble de ces documents numérisés au format « CD » (LPCM - 16 bits - 44,1 kHz) a été par la suite transféré au format WAV et stocké sur cartouches LTO.

D’autres fonds originaux enregistrés au format WAV sont issus d’enregistrements musicaux, collectes, conférences et entretiens sont présents dans les collections de la BnF. Ils peuvent être issus de numérisation ou de recopie de supports numériques, comme par exemple de cassettes R-DAT.

Depuis 2009, l’ensemble des fichiers audio de sauvegarde issus des numérisations sont au format WAV (LPCM - 24 bits - 96 kHz). Pour des enregistrements de longue durée, les fichiers sont au format WAV RF64. Pour des enregistrements devant conserver des informations de synchronisation, le format de fichier BWF a été retenu.
