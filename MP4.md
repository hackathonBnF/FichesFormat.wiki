# MP4 (conteneur) ![Statut](https://img.shields.io/badge/-validée-success)

## Description
Le format **MP4**, ou **« MPEG-4 part 14 »**, est un format conteneur pour des contenus multimédia.
 
Le format de fichier MP4 connu sous le nom de « version 1 » a été publié en 2001 sous la référence [ISO/IEC 14496-1:2001](https://www.iso.org/standard/34903.html), en tant que révision du MPEG-4 Partie 1 : _Systems_. 
En 2003, la première version du format de fichier MP4 a été révisée et remplacée par le format de fichier MPEG-4 Partie 14 : Format de fichier MP4 ([ISO/IEC 14496-14:2003](https://www.iso.org/fr/standard/38538.html)), communément appelé format de fichier MPEG-4 « version 2 ».
Le format de fichier MP4 a été généralisé dans le format _ISO Base Media File_ ([ISO/IEC 14496-12:2004](https://www.iso.org/fr/standard/38539.html) ou [ISO/IEC 15444-12:2004](https://www.iso.org/fr/standard/38612.html)), qui définit une structure générale pour les fichiers médias.

Le conteneur MP4 principalement spécifié par la norme de fichier média ISO/IEC 14496-12 est directement fondé sur le format de fichier [MOV](MOV). La structure de MPEG-4 Partie 14 est très proche de celle du format de fichier MOV, mais impose en outre la prise en charge des descripteurs d'objets initiaux (IOD) et d'autres caractéristiques MPEG.

Ce format permet d'embarquer plusieurs pistes (_tracks_) qui peuvent contenir des données de plusieurs types : audio, vidéo, image, texte (en particulier, pour les sous-titres). Comme la plupart des formats de conteneurs modernes, il permet le _streaming_ en ligne.

## Sociabilité

Ce format est très largement utilisé pour diffuser de la vidéo sur le web. Normalisé, il concilie facilité de production, compression efficace et diffusion aisée. Il fait partie des formats [reconnus](https://developer.mozilla.org/zh-TW/docs/Web/HTML/Supported_media_formats#mp4_h.264_(aac_or_mp3)) par les navigateurs dans la balise `<video>`.

Enfin, son caractère multi-plateforme lui assure un support généralisé tant sur des ordinateurs que dans des appareils tels que les téléphones portables, les lecteurs vidéo ou les consoles de jeux.

## Relations à d’autres formats

Directement inspiré du format [MOV](MOV) d'Apple, qui a permis l'élaboration de la norme _ISO Base Media File Format_ (ISO MPEG-4 Part 12), le MP4 en est une extension, normalisé sous la dénomination MPEG-4 Part 14.

En tant que format conteneur pour les contenus multimédia, il peut embarquer un grand nombre de codecs audio et vidéo mais aussi textuels (pour les sous-titres). On peut citer notamment :
- vidéo : H.265, [H.264](H264) ou MPEG-4 Part 2 ;
- son : [AAC](AAC), MPEG-4 Part 3 ou [MP3](MP3) ;
- sous-titres : [MPEG-4 Timed Text](https://fr.wikipedia.org/wiki/MPEG-4_Partie_17).
## Versions

Formellement, il existe deux versions du format.
* Le format de fichier MP4 connu sous le nom de « version 1 » a été publié en 2001 sous la référence [ISO/IEC 14496-1:2001](https://www.iso.org/standard/34903.html), en tant que révision du MPEG-4 Partie 1 : _Systems_. 
* En 2003, la première version du format de fichier MP4 a été révisée et remplacée par le format de fichier MPEG-4 Partie 14 : Format de fichier MP4 ([ISO/IEC 14496-14:2003](https://www.iso.org/fr/standard/38538.html)), communément appelé format de fichier MPEG-4 « version 2 ». C'est cette version qui est la plus utilisée et répandue.

## Contenu

Les données vidéo, audio, image (par exemple pour embarquer un visuel) ou texte sont embarquées dans des « boîtes » (_boxes_, analogues aux « atomes » du MOV). Chacune d'entre elles est identifiée par un type sur quatre octets (parfois désigné sous le vocable de _fourcc_) : par exemple `avc1` pour du H.264 ou `mp4a` pour la partie son avec `esds` indiquant le codec à utiliser.

Ces boîtes sont organisées sous forme d'arborescence. Le format MP4 est conçu pour séparer les métadonnées, qui sont toutes décrites dans une arborescence qui commence à la boite racine typée `moov`, et les données qui sont incluses dans une ou des boîtes typées `mdat`, potentiellement dans des fichiers séparés.

Les différents types de boîte doivent être référencés dans le registre officiel des formats de fichier basés sur _ISO Base Media File Format_, [MP4RA](https://mp4ra.org/#/).

## Organisme de maintenance et documentation de référence

Développé par le _Motion Picture Experts Group_ (MPEG) en tant que groupe de travail ISO/IEC JTC-1 (JTC1/SC29/WG11), le standard est porté par l'ISO.

1e date|Date actuelle|Version|Norme|Description
---------|----|-------|-----|-----------
2001|2010|MP4 file format version 1|ISO/IEC [14496-1:2010](https://www.iso.org/standard/55688.html)|MPEG-4 Part 1 (Systems), First edition
2003|2020|MP4 file format version 2|ISO/IEC [14496-14:2020](https://www.iso.org/standard/79110.html)|MPEG-4 Part 14 (MP4 file format), Second edition 

En complément, dans la mesure où MP4 est une extension du format _ISO Base Media File Format_, la partie 12 de la norme MPEG-4 ([ISO/IEC 14496-12](https://www.iso.org/fr/standard/38539.html)) est également nécessaire pour disposer d'une documentation complète sur le format.

Un [résumé conséquent de chaque partie de la norme MPEG-4](https://mpeg.chiariglione.org/standards/mpeg-4) est disponible sur l'ancien site officiel du _Moving Picture Experts Group_.

## Identifiants

Extension : `.mp4`. D'autres extensions de fichiers sont également utilisées, telles que .m4v, .m4p (pour « protected », protégé par DRM), .m4b (pour « book », livres audio Apple), .m4e, .m4r (pour « ringtone », sonnerie de téléphone) ou .m4a (pour « audio », contenu audio seul).

Types MIME : `video/mp4` (contenu vidéo avec ou sans audio), `audio/mp4` (contenu audio seul).

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q336316](https://www.wikidata.org/wiki/Q336316)   |
|   Bibliothèque du Congrès  |    [fdd000037](https://www.loc.gov/preservation/digital/formats/fdd/fdd000037.shtml) pour le MPEG-4 « version 1 »<br>[fdd000155](https://www.loc.gov/preservation/digital/formats/fdd/fdd000155.shtml) pour le MPEG-4 « version 2 »<br>[fdd000137](https://www.loc.gov/preservation/digital/formats/fdd/fdd000137.shtml) pour le MPEG-4 Advanced Video Coding (Non-FRExt Extensions) Part 15<br>[fdd000156](https://www.loc.gov/preservation/digital/formats/fdd/fdd000156.shtml) pour le MPEG-4 « textual format » (XMT) Part 11|
| PRONOM        |   [fmt/199](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=924)     |
| File Format   |  [MP4](http://fileformats.archiveteam.org/wiki/MP4)    | 
## Caractéristiques techniques

Le format MP4 est un format binaire, ce qui optimise sa compacité (CPO-COM).

Il est aisément extensible par l'utilisation de boîtes de type nouveau ou de type `uuid` réservés. Ces boîtes pourront être ignorées par les lecteurs ne les prenant pas en charge sans empêcher la lecture du fichier.

Le concept de boîte étant très générique, il est possible de gérer un très grand nombre de types de contenu et d'usage. Par exemple, l'ajout de boîtes de type `hint` autorise un usage en flux (_streaming_) des données.

Des **mesures techniques de protection** (CPO-PRO) peuvent être incluses en chiffrant les flux de données. Ce chiffrement est indiqué en utilisant des types de boîtes différents (par exemple, `encv` pour les données video ou `enca` pour l'audio) et en spécifiant les méthodes en utilisant le standard IPMP (_Intellectual Property Management and Protection_).

La tolérance à l'erreur (**CPO-ROB**) est augmentée par la séparation entre métadonnées et données. Elle est néanmoins très dépendante du protocole de transport ainsi que des codecs utilisés.

Afin de faciliter l'édition, le format permet de référencer les composants média sans les embarquer dans le ficher. Les fichiers MP4 qui utilisent cette fonctionnalité ne sont donc pas **auto-suffisants** (CPO-AUT).

## Métadonnées internes
Le format définit des métadonnées internes, portées par des boîtes particulières : on citera notamment `moov/mvhd`, `moov/udta/cprt`, `moov/trak/tkhd`, `moov/trak/udta/cprt`.

Par ailleurs, il est également possible d'ajouter des métadonnées en XMP, dans une boîte de type `uuid`. Dans ce cas, il est nécessaire de synchroniser ces informations, voir en particulier le [Extensible Metadata Platform (XMP) Specification: Part 3, Storage in Files](https://www.adobe.io/open/standards/xmp.html).

## Outils connus par la BnF

L'outil d'analyse et d'extraction de métadonnées techniques pour la BnF est [`MediaInfo`](https://mediaarea.net/fr/MediaInfo), qui dispose d'une sortie native dans le format de métadonnées de caractérisation préféré par la BnF, MPEG-7.

De nombreux outils permettent de manipuler les fichiers MP4. On peut citer notamment les bibliothèques logicielles [MP4v2](http://mp4v2.org/) et [MP4Box](https://wiki.gpac.io/MP4Box/MP4Box/#content-packaging). L'outil [Exiftool](https://exiftool.org/) lit et écrit les métadonnées internes pour ce format.

L'outil [`ffmpeg`](https://www.ffmpeg.org/) permet le décodage et la conversion de et vers ce format.

## Usage ou présence dans les collections de la BnF
Depuis quelques années la BnF numérise certains documents avec un conteneur MP4  et un codec [H.264](H264). 

Par ailleurs, le MP4 est utilisé pour la diffusion sur Gallica.

Dans les collections de la BnF sont présents, au titre du Dépôt légal ou de divers dons et dépôts, des documents au format MP4 et actuellement sauvegardées dans le Système Audiovisuel de la BnF.

Des partenaires de la BnF (Centre Pompidou Virtuel ou Centre National du Cinéma) reçoivent ou produisent ce format pour les films numériques.
