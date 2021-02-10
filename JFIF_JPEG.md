# JPEG File Interchange Format (JPEG) ![Statut](https://img.shields.io/badge/-validée-success) 
## Description
Cette entrée décrit le standard d’encodage et de compression d’images matricielles JPEG ainsi que son format conteneur le plus courant : JFIF.
L’algorithme JPEG n’est applicable qu’aux images en couleur ou en niveaux de gris, non à celles binarisées. Il implique une compression forcément irréversible, appliquée à chaque enregistrement. Ce format est donc particulièrement adapté à un usage de diffusion.
## Sociabilité
Le format JFIF/JPEG est très largement utilisé pour la diffusion des images en ligne. À la date de publication de ce document (2019), il était néanmoins légèrement moins répandu que le format PNG (voir sur le [site de W3Techs, Usage of File Formats for websites](https://w3techs.com/technologies/overview/image_format/all)).
## Relations à d'autres formats
## Versions
Il existe une méthode de compression sans perte décrite dans la norme [ISO/IEC 14495](https://www.iso.org/fr/standard/22397.html), mais son usage est très limité.
## Contenu
Le flux image compressé selon l'algorithme JPEG ne gère qu'une profondeur d'encodage maximale de 8 bits par couche. Par conséquent, les données encodant la couleur sur 16 bits par couche seront réduites à 8 bits lors de la conversion.

Les fichiers JFIF/JPEG contiennent plusieurs segments, introduits par des marqueurs sur deux octets (en hexadécimal, '0xFF' puis un octet spécifique au segment). Les images JFIF peuvent contenir une vignette dans un segment de marqueur APP1.
## Documents de référence
Eric Hamilton, JPEG File Interchange Format version 1.02, 1er septembre 1992. Disponible sur https://www.w3.org/Graphics/JPEG/jfif3.pdf (consulté le 03/12/2020).
La méthode de compression JPEG est décrite par les normes [ISO/IEC 10918](https://www.iso.org/fr/standard/18902.html) et ISO/IEC 14495 (compression sans perte).
## Identifiants
On indiquera dans cette section le(s) identifiant(s) correspondant au format dans les registres de formats [_Sustainability of Digital Formats_](https://www.loc.gov/preservation/digital/formats/)  de la _Bibliothèque du Congrès_, [Wikidata](https://www.wikidata.org/) et [PRONOM](http://www.nationalarchives.gov.uk/PRONOM/) des _Archives nationales britanniques_ .

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q26329975](https://www.wikidata.org/wiki/Q26329975)    |
|   Bibliothèque du Congrès  |    [fdd000018](https://www.loc.gov/preservation/digital/formats/fdd/fdd000018.shtml)   |
| PRONOM        |   [fmt/42](https://www.nationalarchives.gov.uk/PRONOM/fmt/42) (version 1.00), [fmt/43](https://www.nationalarchives.gov.uk/PRONOM/fmt/43) (version 1.01), [fmt/44](https://www.nationalarchives.gov.uk/PRONOM/fmt/44) (version 1.02)    |
## Caractéristiques techniques
Tous les visualiseurs n’étant pas à même de traiter correctement des fichiers JPEG dans un espace couleur CMYK ou CIE `L*a*b*`, il est recommandé d’utiliser l’espace couleur RGB.

Si la BnF est amenée à convertir en JFIF/JPEG des photographies numériques livrées dans d'autres formats, elle n'appliquera pas de compression en plus de celle directement issue de l'algorithme.

L'algorithme de compression JPEG permet de choisir entre plusieurs modes, notamment 'Baseline' et 'Progressive'. Ce dernier mode optimise l'affichage pour le web en contenant un nombre paramétrable de scans de précision croissante, qui sont successivement chargés par le navigateur. 
## Métadonnées internes
Le format conteneur JFIF peut embarquer des flux complémentaires au flux image JPEG (informations sur la résolution et métadonnées aux formats EXIF, [IPTC](IPTC-Photo-Metadata-Standard) et XMP).
## Outils
Les outils utilisés par la BnF sont les suivants:
- pour la caractérisation et la validation : [JHOVE](http://jhove.openpreservation.org/)
- pour la visualisation : [XnView](https://www.xnview.com/fr/).
## Formats de métadonnées techniques
[Metadata for Images in XML (MIX)](http://www.loc.gov/standards/mix/)

## Usage ou présence dans les collections de la BnF
Le format JPEG a été utilisé pendant une dizaine d'années pour la numérisation de pages couleur, il a ensuite été remplacé par le TIFF non compressé, puis par le [JPEG2000](JPEG_2000_BnF). 
