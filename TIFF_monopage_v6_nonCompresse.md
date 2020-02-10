# TIFF monopage v. 6.0 non compressé ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description
Le format TIFF (_Tag(ged) Image File Format_) est un format image ouvert et bien documenté permettant de conserver des flux image compressés ou non. Développé par Aldus et Microsoft, il est désormais maintenu par Adobe.
## Sociabilité
Une évaluation du niveau d’adoption du format, de sa(ses) communauté(s) d'utilisateurs et du niveau de support logiciel et matériel.
## Relations à d’autres formats
Plusieurs variantes (extensions ou restrictions) du format TIFF ont été définies pour des besoins spécifiques. On citera notamment
* GeoTIFF pour les images géoréférencées.
* BigTIFF pour les images de plus de 4 gigaoctets.
* TIFF/EP (TIFF/Electronic Photography), format brut pour les photographies numériques.
## Versions
S’il a différentes versions ayant un impact significatif sur la durabilité des données.
## Organisme de maintenance et documentation de référence
Site officiel : https://www.adobe.io/open/standards/TIFF.html.
## Identifiants
On indiquera dans cette section le(s) identifiant(s) correspondant au format dans les registres de formats [_Sustainability of Digital Formats_](https://www.loc.gov/preservation/digital/formats/)  de la _Library of Congress_, [Wikidata](https://www.wikidata.org/), [PRONOM](http://www.nationalarchives.gov.uk/PRONOM/) de _The National Archives_ et le wiki [_Just Solve the File Format Problem_](http://fileformats.archiveteam.org) .

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q](https://www.wikidata.org/wiki/Q)    |
|   Bibliothèque du Congrès  |    [fdd](https://www.loc.gov/preservation/digital/formats/fdd/fdd.shtml)   |
| PRONOM        |   [fmt/](https://www.nationalarchives.gov.uk/PRONOM/fmt/)     |
| Just Solve the File Format Problem      |   [XXX](http://fileformats.archiveteam.org/wiki/)     |
## Caractéristiques techniques
Référentiel BnF : section 4 du référentiel de numérisation des documents opaques.

Les profondeurs de couleur recommandées sont soit 24 bits (couleurs vraies) ou 8 bits (niveaux de gris).

Plusieurs méthodes de compression peuvent être utilisés pour le flux image contenu dans un conteneur TIFF :
* ITU-T (CCITT) groupe 4
* JPEG
* LZW
* etc.

La BnF recommande que le flux image contenu dans le fichier TIFF ne soit pas compressé. Un fichier TIFF non compressé est plus robuste : une altération ne rendra illisible que la zone concernée alors qu’un TIFF compressé altéré dans la même mesure sera vraisemblablement illisible dans son intégralité.

La BnF recommande fortement que les fichiers TIFF embarquent le profil colorimétrique ICC. La BnF utilise le profil Adobe 98 mais d’autres profils peuvent être choisis selon l’usage (profil plus limité pour la diffusion, par ex. sRGB, ou plus large plus la conservation, par ex. DonRGB).

Il existe une variante multi-pages, qui n’est pas recommandée (cf. [standard](https://www.itu.int/itudoc/itu-t/com16/tiff-fx/docs/tiff6.pdf) : « A Baseline . TIFF reader is not required to read any IFDs beyond the first one. »
## Métadonnées internes
Outre le flux image, le format TIFF permet d’embarquer des métadonnées internes de différents formats (EXIF, [IPTC](IPTC), XMP).

Il est recommandé d’intégrer des informations descriptives et de provenance sous la forme de métadonnées internes « tag TIFF ». On pourra s’inspirer des pratiques BnF décrites à la section ? du référentiel ?.
## Outils
JHOVE (caractérisation et validation) (http://jhove.openpreservation.org/)  à partir de sa version 1.18.
## Format(s) de métadonnées de caractérisation

[Metadata for Images in XML (MIX)](http://www.loc.gov/standards/mix/)