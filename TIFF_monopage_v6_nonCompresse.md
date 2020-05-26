# TIFF monopage v. 6.0 non compressé ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description
Le format TIFF (_Tag(ged) Image File Format_) est un format image ouvert et bien documenté permettant de conserver des flux image compressés ou non. Développé par Aldus et Microsoft, il est désormais maintenu par Adobe.
## Sociabilité
Ce format bien éprouvé est largement utilisé, en particulier en numérisation.
## Relations à d’autres formats
Plusieurs variantes (extensions ou restrictions) du format TIFF ont été définies pour des besoins spécifiques. On citera notamment
* GeoTIFF pour les images géoréférencées.
* BigTIFF pour les images de plus de 4 gigaoctets.
* TIFF/EP (TIFF/Electronic Photography), format brut pour les photographies numériques.
## Versions
S’il a différentes versions ayant un impact significatif sur la durabilité des données.
## Organisme de maintenance et documentation de référence
Site officiel : https://www.adobe.io/open/standards/TIFF.html.

La British Library a réalisé une évaluation de ce format pour la préservation à long terme, accessible sur https://wiki.dpconline.org/images/6/64/TIFF_Assessment_v1.3.pdf
## Identifiants
On indiquera dans cette section le(s) identifiant(s) correspondant au format dans les registres de formats [_Sustainability of Digital Formats_](https://www.loc.gov/preservation/digital/formats/)  de la _Library of Congress_, [Wikidata](https://www.wikidata.org/), [PRONOM](http://www.nationalarchives.gov.uk/PRONOM/) de _The National Archives_ et le wiki [_Just Solve the File Format Problem_](http://fileformats.archiveteam.org) .

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q215106](https://www.wikidata.org/wiki/Q215106)    |
|   Bibliothèque du Congrès  |    [fdd000022](http://www.digitalpreservation.gov/formats/fdd/fdd000022.shtml)   |
| PRONOM        |   [fmt/353](https://www.nationalarchives.gov.uk/PRONOM/fmt/353)     |
| Just Solve the File Format Problem      |   [TIFF](http://fileformats.archiveteam.org/wiki/TIFF)     |
## Caractéristiques techniques

Les exigences BnF sur les images TIFF livrées à la BnF dans le cadre de ses marchés de numérisation sont décrites dans [la section 4 du référentiel de numérisation des documents opaques](https://www.bnf.fr/sites/default/files/2018-11/ref_num_doc_opaques_v2.pdf#page=9).

Les profondeurs de couleur recommandées sont : 
* soit 24 bits (pour les images en couleur) 
* soit 8 bits (pour les images en niveaux de gris).

Plusieurs méthodes de compression peuvent être utilisés pour le flux image contenu dans un conteneur TIFF :
* LZW
* JPEG
* etc.

La BnF recommande que le flux image contenu dans le fichier TIFF **ne soit pas compressé**. Un fichier TIFF non compressé est plus robuste : une altération ne rendra illisible que la zone concernée alors qu’un TIFF compressé altéré dans la même mesure sera vraisemblablement illisible.

La BnF recommande fortement que les fichiers TIFF _en couleur_ embarquent le profil colorimétrique ICC. La BnF utilise le profil Adobe 98 mais d’autres profils peuvent être choisis selon l’usage (profil plus limité pour la diffusion, par ex. sRGB, ou plus large pour la conservation, par ex. DonRGB).

Il existe une variante multi-pages, qui n’est pas recommandée (cf. [standard](https://www.itu.int/itudoc/itu-t/com16/tiff-fx/docs/tiff6.pdf) : « A Baseline TIFF reader is not required to read any IFDs beyond the first one. »

## Métadonnées internes

Outre le flux image, le format TIFF permet d’embarquer des métadonnées internes de différents formats (EXIF, [IPTC](IPTC), XMP).

Il est recommandé d’intégrer des informations descriptives et de provenance sous la forme de métadonnées internes « tag TIFF ». On pourra s’inspirer des pratiques BnF décrites à [l'annexe 1 du référentiel de numérisation des documents opaques](https://www.bnf.fr/sites/default/files/2018-11/ref_num_doc_opaques_v2.pdf#page=59).

## Outils

* Pour la caractérisation et validation, l'outil [JHOVE](http://jhove.openpreservation.org/)  à partir de sa version 1.18.

## Format(s) de métadonnées de caractérisation

[Metadata for Images in XML (MIX)](http://www.loc.gov/standards/mix/)