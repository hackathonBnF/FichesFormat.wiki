# WAVE / WAVE RF64 ![Statut](https://img.shields.io/badge/-à_valider-blue)

## Description
Le format WAVE (_Waveform Audio File Format_) ou WAV en rapport avec son extension de fichier .wav est un format conteneur mis au point par Microsoft et IBM en 1991 afin de transporter des flux audio. Le format WAVE est construit conformément à la structure _Resource Interchange File Format_, c'est pourquoi on parle aussi parfois de « RIFF/WAVE ».
## Sociabilité
Le format WAVE est très largement géré par les logiciels et matériels audiovisuels. Il est devenu de facto un « standard » et demeure aujourd'hui encore le format de prédilection pour la production musicale et audiovisuelle _broadcast_ et l’archivage du son (cf. les [Recommandations pour la production et la conservation des objets audionumériques produites par l'IASA TC-04](https://www.iasa-web.org/tc04-fr/2-cl%C3%A9s-du-num%C3%A9rique-principes)).

L'emploi du format WAV est standardisé sous Windows, Linux ; son pendant sous la plate-forme Apple est l'AIFF/AIFC.

Par ailleurs, plusieurs nouveaux blocs de données ont été standardisés par l'EBU avec le [BWF (_Broadcast Wave Format_)](BWF), permettant d'ajouter aux fichiers WAVE diverses métadonnées comme le Time Code, la localisation, ou encore l'ajout de remarques sur la qualité de prise de son.

Certains logiciels limitent les fichiers WAVE à 2 Go, mais le format WAVE est en réalité limité à une taille de fichier de 4 Go, ce qui peut être problématique dans certains domaines. Cette limite de 4 Go a été repoussée avec le format RF64, qui l'étend jusqu'à 2048 pébioctets. Le format RF64, bien que reposant sur le format WAVE, n'est cependant pas rétro-compatible, et nécessite par conséquent un lecteur adapté.

## Relations à d’autres formats
_Attention : il existe [un format nommé "WAVE64"](http://fileformats.archiveteam.org/wiki/Sony_Wave64) qui a été développé par Sony et est propriétaire._
## Contenu
Le plus souvent, le format WAVE embarque des flux audio LPCM (_linear pulse-code modulation_) sans perte, mais il peut aussi contenir des flux audio compressés (avec perte) de type [MP3](https://fr.wikipedia.org/wiki/MP3), [AC-3](https://fr.wikipedia.org/wiki/Dolby_Digital), [ATRAC](https://fr.wikipedia.org/wiki/Adaptive_Transform_Acoustic_Coding) ou [ADPCM](https://fr.wikipedia.org/wiki/Adaptive_Differential_Pulse_Code_Modulation). 

Les données audio LPCM ont une profondeur d’échantillonnage de 4 à 32 bits. Les caractéristiques du flux LPCM les plus courantes sont 16 bits / 44,1 kHz (qualité CD) et 24 bits / 88,2, 96 ou 192 kHz (haute qualité).

La BnF préconise l'emploi du codage LPCM pour le flux audio avec des paramètres de 24 bits et 96 kHz.

Le format WAVE peut également embarquer des flux LPCM « très haute définition » avec une profondeur d'échantillonnage sur 24 bits et des fréquences d’échantillonnage de 352,8 kHz à 384 kHz. Ce type de flux audio est nommé DXD. Ce standard est souvent utilisé dans les étapes intermédiaires de production de fichiers [DSD](DSD).
## Organisme de maintenance et documentation de référence
La documentation du format RIFF/WAVE est accessible via les documents suivants :
* Multimedia Programming Interface and Data Specifications 1.0 (voir pages 56-65). <http://www.tactilemedia.com/info/MCI_Control_Info.html>
* New Multimedia Data Types and Data Techniques (voir pages 12-22). <https://web.archive.org/web/20060216051416/https://www.microsoft.com/whdc/device/audio/multichaud.mspx>
* Multiple Channel Audio Data and WAVE Files. <http://www-mmsp.ece.mcgill.ca/Documents/AudioFormats/WAVE/WAVE.html>
## Identifiants
On indiquera dans cette section le(s) identifiant(s) correspondant au format dans les registres de formats [_Sustainability of Digital Formats_](https://www.loc.gov/preservation/digital/formats/)  de la _Library of Congress_, [Wikidata](https://www.wikidata.org/), [PRONOM](http://www.nationalarchives.gov.uk/PRONOM/) de _The National Archives_ et le wiki [_Just Solve the File Format Problem_](http://fileformats.archiveteam.org) .

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q217570](https://www.wikidata.org/wiki/Q217570) pour le format de fichier RIFF/WAVE<br>[Q3241497](https://www.wikidata.org/wiki/Q3241497) pour le codec LPCM<br>[Q3928266](https://www.wikidata.org/wiki/Q3928266) pour le format de fichier WAVE RF64    |
|   Bibliothèque du Congrès  |    [fdd000001](http://www.loc.gov/preservation/digital/formats/fdd/fdd000001.shtml) pour le format de fichier RIFF/WAVE<br>[fdd000011](http://www.loc.gov/preservation/digital/formats/fdd/fdd000011.shtml) pour le codec LPCM  |
| PRONOM        |   [fmt/6](https://www.nationalarchives.gov.uk/PRONOM/fmt/6)  pour le format RIFF/WAVE<br>[fmt/712](https://www.nationalarchives.gov.uk/PRONOM/fmt/712)  pour le format RF64   |
| Just Solve the File Format Problem      |   [WAVE](http://fileformats.archiveteam.org/wiki/WAVE)     |
## Caractéristiques techniques
Jusqu'à Windows 2000, le format WAVE pouvait comprendre des données audio sur 1 ou 2 canaux. A partir de Windows 2000, le format supporte le multi-canal.
## Métadonnées internes
Le format WAVE peut embarquer des métadonnées internes selon le formalisme [RIFF tags](https://exiftool.org/TagNames/RIFF.html). La BnF recommande d'insérer dans les fichiers WAVE issus d'une numérisation des métadonnées minimales d'identification. On pourra pour les définir s'appuyer sur les [recommandations fournies par la _Federal Agencies Digitization Guidelines Initiative_](http://www.digitizationguidelines.gov/audio-visual/documents/Embed_Guideline_20120423.pdf). Le sous-ensemble des RIFF tags défini par ces recommandations est éditable par l'outil [`BWF MetaEdit`](https://mediaarea.net/BWFMetaEdit).
## Outils
L'outil d'analyse et d'extraction de métadonnées techniques est MediaInfo.

L'outil de validation du format RIFF/WAVE est le [module WAVE du logiciel JHOVE](http://jhove.openpreservation.org/modules/wave/)
## Format de métadonnées de caractérisation
Le format MPEG-7 est le format de métadonnées techniques préféré par la BnF pour le format WAVE. Il s'agit d'un des formats de sortie natif de l'outil [`MediaInfo`](https://mediaarea.net/fr/MediaInfo).