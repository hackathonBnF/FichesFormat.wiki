# GeoPackage (GPKG) ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description
GeoPackage, OGC GeoPackage ou GPKG est un format cartographique de données vectorielles et maillées, fondé sur SQLite et créé en 2014. Il est maintenu et standardisé par l'Open geospatial consortium (OGC) qui publie ses spécifications. (CPO-LIB) (CPO-DOC) (CPO-STAB). 

GeoPackage se prête à la constitution de plusieurs types de documents cartographiques numériques. Il permet, avec ses extensions, l'encodage direct de bases de données géographiques vectorielles, de bases de statistiques géographiques et la conteneurisation de collections d'images et de grilles (à bande unique) matricielles. GeoPackage a été conçu pour dépasser les limitations en polyvalence, performances, expressivité, compacité ou robustesse des formats existants, notamment le Shapefile. (CPO-EXP) 

Pour la préservation GeoPackage présente de bonnes performances sur tous les critères définis par la BnF. Il a déjà été adopté par des institutions de référence (LoC, NARA). Ses seuls handicaps sont une adoption par les producteurs qui reste à confirmer et une transparence moindre que les formats textuels. 

## Sociabilité
Le format GeoPackage est d'un usage croissant pour la diffusion des bases de données géographiques vectorielles. Des agences nationales de cartographie comme l'[IGN française](https://geoservices.ign.fr/bdtopo), [Ordnance Survey](https://www.ordnancesurvey.co.uk/products/os-mastermap-topography-layer#technical) ou [l'OFTS (SwissTopo)](https://www.swisstopo.admin.ch/fr/modele-du-territoire-swisstlm3d) l'ont adopté parmi les formats de diffusion de leur base de donnée topographique de référence. L'USGS l'utilise pour [diverses bases topographiques](https://apps.nationalmap.gov/datasets/). Le site Geofabrik propose désormais ses [imports d'OpenStreetMap en Geopackage](https://www.geofabrik.de/data/vector-data.html). 

En préservation numérique, le [format](https://www.loc.gov/preservation/digital/formats/fdd/fdd000520.shtml) est le seul qui soit préféré par la Bibliothèque du Congrès pour [toutes ses catégories de données](https://www.loc.gov/preservation/resources/rfs/geo-carto.html). Il figure également parmi les [formats géographiques préférés par les Archives nationales des Etats-Unis](https://www.archives.gov/records-mgmt/policy/transfer-guidance-tables.html#geospatialformats). (CPO-SOC)  

Le format est pris en charge par les principaux Systèmes d'information géographique, notamment QGIS et ARCGIS. Il est lu par [la bibliothèque GDAL](https://gdal.org/en/latest/index.html) (CPO-OUT)

## Relations à d’autres formats
GeoPackage est fondé sur [la version 3 de la base de donnée SQLite](https://www.loc.gov/preservation/digital/formats/fdd/fdd000461.shtml) qui propose des fichiers de bases de données indépendants de leur environnement d'exploitation. 

GeoPackage peut contenir des tuiles images PNG, JPEG et WebP ainsi que des grilles dans une version restreinte de TIFF. 

L'extension officielle _Related tables_ permet d'inclure dans les GPKG des fichiers multimédia dont le type MIME appartient au [répertoire IANA](https://www.iana.org/assignments/media-types/media-types.xhtml). Les spécifications visent principalement l'adjonction de photographies, sons, vidéos et PDF, par exemple l'image d'un bâtiment lié à l'objet cartographique correspondant dans la base de données.  

Les fichiers [GeoPDF](https://www.loc.gov/preservation/digital/formats/fdd/fdd000522.shtml) peuvent contenir des GPKG.  

## Versions
La dernière version est la version 1.4 de 2024. Toutes les versions des spécifications sont disponibles sur le [site du GeoPackage](http://www.geopackage.org/) vers lequel renvoient les liens du site de l'OGC.  

## Contenu 
**1. Deux tables sont obligatoires dans un GeoPackage :**

- _**gpkg_spatial_ref_sys : renseigne sur les systèmes de référence**_ (CRS) utilisés dans les données. Ils doivent être définis en WKT (Well-Known Text) et une entrée doit obligatoirement porter sur WGS-84, même si les données n'utilisent pas ce système.

- **_gpkg_contents : index décrivant les tables de données du fichier_** GeoPackage. Il indique le nom des tables, leur type de données, les coordonnées de leur rectangle englobant, leur date de dernière modification et leur système de référence.


**2. Deux types de contenus cartographiques sont possibles dans un GeoPackage standard :**

- _**Les données géographiques vectorielles :**_ des tables attributaires stockent la sémantique et la géométrie des objets. Un index des géométries de ces tables figure dans une table obligatoire gpkg_geometry_columns. 

- _**Les collections d'images matricielles :**_ les deux types MIME acceptés sont le PNG et le JPEG. Les fichiers images élémentaires sont nommés "tuiles", ils forment des "matrices", éventuellement pyramidales, organisées par la table gpkg_tile_matrix_set. 

_**GeoPackage peut aussi contenir des données attributaires**_, non-cartographiques (bases de statistiques géographiques) : tables de données sans géométrie explicitement décrite mais revoyant à un système de référence indirect (adresses, codes etc).


**3. Des "extensions" permettent d'exploiter des fonctions supplémentaires**. 

Les [extensions approuvées par l'OGC figurent dans les spécifications](https://www.geopackage.org/spec140/index.html#registered_extensions). Une table gpkg_extensions répertorie les extensions utilisées par un fichier GPKG. Les extensions OGC permettent : 

- l'utilisation de _**géométries complexes additionnelles**_, 

- l'utilisation d'_**index spatiaux R-tree**_ pour améliorer les recherches dans les tables comportant plusieurs milliers de lignes, 

- la création de _**niveaux de zooms non compris dans la norme principale**_, 

- l'utilisation de _**tuiles au [format WebP](https://fr.wikipedia.org/wiki/WebP)**_, 

- l'ajout d'une _**table de métadonnées riches**_ (stockage des styles, généalogie des données, modèle et schéma de données), 

- l'ajout d'un _**schéma détaillé des tables**_ allant au delà des possibilités permises par SQLite pour décrire sa structure,  

- l'utilisation du _**standard OGC pour Well known text**_ de 2019 pour les systèmes de référence,

- la création de _**bases de données géographiques matricielles à bande unique**_, pour stocker des grilles régulières, en particulier les modèles d'élévation, dans les formats [TIFF (limité)](https://docs.ogc.org/is/17-066r1/17-066r1.html#_tiff_encoding) et PNG, 

- l'intégration au fichier GeoPackage (dans un BLOB, Binary Large Object) de _**fichiers multimédia additionnels**_ liés aux informations géographiques du GPKG. 

Les développeurs peuvent créer d'autres extensions pour GeoPackage qui ne portent pas l'extension .gpkg. [Le site officiel du GeoPackage les répertorie](https://www.geopackage.org/extensions.html). Elles permettent notamment de stocker des tuiles vectorielles et de la symbologie. 

## Organisme de maintenance et documentation de référence
Les spécifications sont maintenues par l'OGC. Tous les états sont disponibles sur le [site du GeoPackage qui est archivé](http://web.archive.org/web/20241210092951/http://www.geopackage.org/) (les liens dans les spécifications vers des annexes hébergées sur le site de l'OGC renvoient aussi à des pages archivées). 

## Identifiants
Extension(s) : .gpkg

Type(s) MIME : si la fiche décrit un format de fichiers (et non un format de flux, audio ou vidéo en particulier), on indique ici le(s) types MIME, en signalant leur caractère officiel (inscrit à l'IANA) ou non.

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q22908624](https://www.wikidata.org/wiki/Q22908624)    |
|   Bibliothèque du Congrès  |    [fdd000520](https://www.loc.gov/preservation/digital/formats/fdd/fdd000520.shtml)   |
| PRONOM        |   [fmt/1700/](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=2536)     |
| Just Solve the File Format Problem      |   [GeoPackage](http://fileformats.archiveteam.org/wiki/GeoPackage)     |

## Caractéristiques techniques
GeoPackage est un format [compact pour des jeux de données vectoriels dépassant plusieurs Mo](https://si.ecrins-parcnational.com/blog/2020-02-geojson-shapefile-geopackage.html). Dans ce rôle il surpasse largement le Shapefile. (CPO-COM).

GeoPackage est un format binaire mais il se fonde sur SQLite pour lequel les outils sont répandus et est pris en charge par les SIG. (CPO-TRA) Sa structure en un fichier unique permet de manipuler ou transférer simplement des données souvent éclatées en une multitude de fichiers dans d'autres formats (SHP, collections de rasters). (CPO-SIM)

GeoPackage est autonome grâce à ses possibilités d'autodocumentation et le mécanisme des extensions qui évite de recourir à des fichiers externes pour faire face à de nouveaux besoins. (CPO-AUT)

GeoPackage ne dispose pas de fonctionnalité native pour protéger les données. (CPO-PRO) 

GeoPackage est robuste. Le format a été conçu pour être utilisé dans des environnement où la connectivité est dégradée. Il impose deux tests d'intégrité qui ne sont qu'optionnels pour les bases SQLite. De plus le format applique la norme ISO Well-Known Binary en ajoutant une fonction d'encodage des ensembles de points vides qui évite leur mauvaise interprétation. (CPO-ROB)


## Métadonnées internes
Trois tables optionnelles du GPKG permettent préciser ou documenter les données : 

- La table gpkg_data_columns : permet de décrire des colonnes spécifiques dans une table GeoPackage (nom, description, contraintes).

- [La table gpkg_metadata](https://www.geopackage.org/spec140/index.html#metadata_table_table_definition) :  permet de stocker des métadonnées dans des formats compatibles avec des types MIME (text/xml par défaut) qui peuvent suivre n'importe quel schéma de métadonnées standardisé comme ISO 19115 et Dublin Core ou encore des schémas UML et GML. 

Son utilisation requiert obligatoirement une table gpkg_metadata_reference qui associe les métadonnées stockées dans gpkg_metadata aux données géographiques du fichier. Les deux tables permettent de mettre en œuvre le modèle hiérarchique de métadonnées de la norme ISO 19115. 
 
## Outils connus par la BnF

• Caractérisation : OGR, les outils SQLite (comme DB Browser for SQLite), QGIS et le logiciel payant FME. 

• Validation : le PDAOK (géoportail néerlandais) a développé un [GeoPackage validator](https://github.com/PDOK/geopackage-validator) qui [peut s'adapter aux exigences d'autres organisations](https://github.com/PDOK/geopackage-validator/issues/115#issuecomment-1529488733).   

• Édition : l'édition et la production de fichiers GeoPackage est faite à partir de [systèmes d'information géographique](https://fr.wikipedia.org/wiki/Liste_des_logiciels_SIG) ou d'outils SQLite. La bibliothèque open source [GDAL](https://gdal.org/) gère également l'ensemble des formats matriciels ou vectoriels géographiques, dont GPKG. Cependant, un éditeur de texte peut aussi en permettre l'édition. 

## Usage ou présence dans les collections de la BnF
La BnF envisage de recevoir les bases de données géographiques vectorielles issues du dépôt légal au format GeoPackage. 