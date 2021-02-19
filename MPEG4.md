# MPEG-4 (conteneur) ![Statut](https://img.shields.io/badge/-en_cours-yellow)

Positionner l'un des statut d'avancement à côté du titre en recopiant le code fourni :
* ![Statut](https://img.shields.io/badge/-en_cours-yellow) `![Statut](https://img.shields.io/badge/-en_cours-yellow)`
* ![Statut](https://img.shields.io/badge/-à_valider-blue) `![Statut](https://img.shields.io/badge/-à_valider-blue)`
* ![Statut](https://img.shields.io/badge/-validée-success) `![Statut](https://img.shields.io/badge/-validée-success)`

_Note : les termes en **gras** sont ceux des critères de préservation mentionnés dans le document général de recommandations._

## Description
Le format **MP4** ou **MPEG-4 part 14** est un format conteneur pour des contenus multimédia.
 
Le format de fichier MP4 connu sous le nom de "version 1" a été publié en 2001 sous la référence [ISO/IEC 14496-1:2001](https://www.iso.org/standard/34903.html), en tant que révision du MPEG-4 Partie 1 : Systems. 
En 2003, la première version du format de fichier MP4 a été révisée et remplacée par le format de fichier MPEG-4 Partie 14 : Format de fichier MP4 ([ISO/IEC 14496-14:2003](https://www.iso.org/fr/standard/38538.html)), communément appelé format de fichier MPEG-4 "version 2". 
Le format de fichier MP4 a été généralisé dans le format ISO Base Media File ([ISO/IEC 14496-12:2004](https://www.iso.org/fr/standard/38539.html) ou [ISO/IEC 15444-12:2004](https://www.iso.org/fr/standard/38612.html)), qui définit une structure générale pour les fichiers médias.

Le conteneur MP4 principalement spécifié par la norme de fichier média ISO/IEC 14496-12 est directement basé sur le format de fichier [MOV](MOV).  MPEG-4 Partie 14 est essentiellement identique au format de fichier QuickTime, mais spécifie formellement la prise en charge des descripteurs d'objets initiaux (IOD) et d'autres caractéristiques MPEG.

Ce format permet d'embarquer plusieurs pistes (tracks) qui peuvent contenir des données de plusieurs types : audio, vidéo, images texte (en particulier, pour les sous-titres). Comme la plupart des formats de conteneurs modernes, il permet le streaming sur Internet.

L’extension de fichier officielle est **.mp4**. 
Il possède également d'autres extensions de fichiers telles que .m4v, .m4p, .m4b, .m4e, m4r et m4a 

## Sociabilité

Ce format est très largement utilisé pour diffuser de la vidéo sur Internet. Bien normalisé, il concilie facilité de production, bonne compression et diffusion facilitée. Il fait partie des formats [reconnus](https://developer.mozilla.org/zh-TW/docs/Web/HTML/Supported_media_formats#mp4_h.264_(aac_or_mp3)) par les navigateurs dans la balise `<video>`.

## Relations à d’autres formats
On précise ici
- si le format est une extension, une restriction ou s’inspire simplement d’un autre format,
- dans le cas d'un codec, s'il a une relation particulière avec un format conteneur donné,
- si le format a des ancêtres et/ou des successeurs officiels.
## Versions
S’il a différentes versions ayant un impact significatif sur la durabilité des données. On évoquera ici le niveau de **stabilité** du format.
## Contenu
_On détaille ici la nature des **contenus additionnels embarqués** et leurs usages. La section en lien [Métadonnées internes](#Métadonnées) fournit plus de détails sur ce type de contenu précis.

Dans le cas d'un format conteneur, on précisera les formats ou les codecs embarqués des différents flux de données._

Le format MPEG-4 peut embarquer des flux vidéo au format [H.264](H264), [MPEG-1/2 layer II](https://en.wikipedia.org/wiki/MPEG-1_Audio_Layer_II) et [MPEG-1/2 layer III](MP3).
## Organisme de maintenance et documentation de référence
Cette section donne l'identifiant du standard / de la norme décrivant le format ou à défaut son site officiel.
## Identifiants

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q336316](https://www.wikidata.org/wiki/Q336316)   |
|   Bibliothèque du Congrès  |    [fdd000037](https://www.loc.gov/preservation/digital/formats/fdd/fdd000037.shtml) pour le MPEG-4 "version 1"<br>[fdd000155](https://https://www.loc.gov/preservation/digital/formats/fdd/fdd000155.shtml) pour le MPEG-4 "version 2"<br>[fdd000137](https://www.loc.gov/preservation/digital/formats/fdd/fdd000137.shtml) pour le MPEG-4 Advanced Video Coding (Non-FRExt Extensions) Part 15<br>[fdd000156](https://www.loc.gov/preservation/digital/formats/fdd/fdd000156.shtml) pour le MPEG-4 "textual format" (XMT) Part 11|
| PRONOM        |   [fmt/199](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=924)     |
| File Format   |  [MP4](http://fileformats.archiveteam.org/wiki/MP4)    | 
## Caractéristiques techniques
On décrira ici les caractéristiques techniques ayant un impact sur la durabilité des données, en particulier sur les critères de **compacité** (algorithme(s) de compression disponibles), **simplicité**, **mécanismes de protection**, **résilience**, **transparence** et **indépendance**.
## Métadonnées internes
Lorsque le format peut embarquer des métadonnées internes, qu'elles soient descriptives ou techniques, on signalera dans cette section le type d’information et le formalisme de ces métadonnées.
## Outils connus par la BnF

L'outil d'analyse et d'extraction de métadonnées techniques est [`MediaInfo`](https://mediaarea.net/fr/MediaInfo).

## Format(s) de métadonnées de caractérisation
Le format MPEG-7 est le format de métadonnées techniques utilisé par la BnF pour ce format. Il s'agit de l'un des formats de sortie natif de l'outil [`MediaInfo`](https://mediaarea.net/fr/MediaInfo).

## Usage ou présence dans les collections de la BnF
Depuis quelques années la BnF numérise certains documents avec un conteneur MP4  et un codec H.264 High Profile, niveau 4.1 (abrégé en `HiP@4.1L`) :
* Pour un signal SD (720×576), avec un sous-échantillonnage de la chrominance à 4:2:0 et des débits de 5, 10, 20 Mb/s, ou à 4:2:2 et 50 Mb/s. 
* Pour un signal HD (1920×1080), avec un sous-échantillonnage de la chrominance à 4:2:0 et un débit de 10 Mb/s, ou à 4:2:2 à 100 Mb/s. 

Par ailleurs, le MP4 est utilisé pour la diffusion sur Gallica.

Dans les collections de la BnF sont présents, au titre du Dépôt légal ou de divers dons et dépôts, des documents au format MP4 et actuellement sauvegardées dans le Système Audiovisuel de la BnF.

Des partenaires de la BnF (Centre Pompidou Virtuel ou Centre National du Cinéma) reçoivent ou produisent ce format pour les films numériques.
