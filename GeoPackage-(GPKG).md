# GeoPackage (GPKG) ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description
GeoPackage, OGC GeoPackage ou GPKG est un format cartographique de données vectorielles et maillées, fondé sur SQLite et créé en 2014. Il est maintenu et standardisé par l'Open geospatial consortium (OGC) qui publie ses spécifications. (CPO-LIB) (CPO-DOC) (CPO-STAB). 

GeoPackage se prête à la constitution de plusieurs types de documents cartographiques numériques. Il permet, avec ses extensions, l'encodage direct de bases de données géographiques vectorielles, de bases de statistiques géographiques et la conteneurisation de collections d'images et de grilles (à bande unique) matricielles. GeoPackage a été conçu pour dépasser les limitations en polyvalence, performances, expressivité, compacité ou robustesse des formats existants, notamment le Shapefile. (CPO-EXP) 

Pour la préservation ses handicaps sont . Ses avantages sont 

## Sociabilité
Le format GeoPackage est d'un usage croissant pour la diffusion des bases de données géographiques vectorielles. Des agences nationales de cartographie comme l'[IGN française](https://geoservices.ign.fr/bdtopo), [Ordnance Survey](https://www.ordnancesurvey.co.uk/products/os-mastermap-topography-layer#technical) ou [l'OFTS (SwissTopo)](https://www.swisstopo.admin.ch/fr/modele-du-territoire-swisstlm3d) l'ont adopté parmi les formats de diffusion de leur base de donnée topographique de référence. L'USGS l'utilise pour [diverses bases topographiques](https://apps.nationalmap.gov/datasets/). Le site Geofabrik propose désormais ses [imports d'OpenStreetMap en Geopackage](https://www.geofabrik.de/data/vector-data.html). 

En préservation numérique, le [format](https://www.loc.gov/preservation/digital/formats/fdd/fdd000520.shtml) est le seul qui soit préféré par la Bibliothèque du Congrès pour [toutes ses catégories de données](https://www.loc.gov/preservation/resources/rfs/geo-carto.html). Il figure également parmi les [formats géographiques préférés par les Archives nationales des Etats-Unis](https://www.archives.gov/records-mgmt/policy/transfer-guidance-tables.html#geospatialformats). (CPO-SOC)  

Le format est pris en charge par les principaux Systèmes d'information géographique, notamment QGIS et ARCGIS. Il est lu par [la bibliothèque GDAL](https://gdal.org/en/latest/index.html) (CPO-OUT)

## Relations à d’autres formats
GeoPackage est fondé sur [la version 3 de la base de donnée SQLite](https://www.loc.gov/preservation/digital/formats/fdd/fdd000461.shtml) qui propose des fichiers de bases de données indépendants de leur environnement d'exploitation. 

GeoPackage peut contenir des tuiles images PNG, JPEG et WebP ainsi que des grilles dans une version restreinte de TIFF. 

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

- la création de _**niveaux de zooms à façon**_, 

- l'utilisation de _**tuiles au [format WebP](https://fr.wikipedia.org/wiki/WebP)**_, 

- l'ajout d'une _**table de métadonnées riches**_ (stockage des styles, généalogie des données, modèle et schéma de données etc.), 

- l'ajout d'un _**schéma détaillé des tables**_ allant au delà des possibilités permises par SQLite pour décrire sa structure,  

- l'utilisation du _**standard OGC pour Well known text**_ de 2019 pour les systèmes de référence,

- la création de _**bases de données géographiques matricielles à bande unique**_, pour stocker des grilles régulières, en particulier les modèles d'élévation, dans les formats [TIFF (limité)](https://docs.ogc.org/is/17-066r1/17-066r1.html#_tiff_encoding) et PNG, 

- l'utilisation de _**tables liant les informations géographiques du GPKG et des données externes**_ comme des fichiers multimédia. 

Les développeurs peuvent créer d'autres extensions pour GeoPackage qui ne portent pas l'extension .gpkg. [Le site officiel du GeoPackage les répertorie](https://www.geopackage.org/extensions.html). Elles permettent notamment de stocker des tuiles vectorielles et de la symbologie. 

## Organisme de maintenance et documentation de référence
Les spécifications sont maintenues par l'OGC. Tous les états sont disponibles sur le [site du GeoPackage qui est archivé](http://web.archive.org/web/20241210092951/http://www.geopackage.org/) (les liens dans les spécifications vers des annexes hébergées sur le site de l'OGC renvoient aussi à des pages archivées). 

## Identifiants
Extension(s) : .asc 

Type(s) MIME : si la fiche décrit un format de fichiers (et non un format de flux, audio ou vidéo en particulier), on indique ici le(s) types MIME, en signalant leur caractère officiel (inscrit à l'IANA) ou non.

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q27349828](https://www.wikidata.org/wiki/Q27349828)    |
|   Bibliothèque du Congrès  |    [fdd000421](https://www.loc.gov/preservation/digital/formats/fdd/fdd000421.shtml)   |
| PRONOM        |   [fmt/](-)     |
| Just Solve the File Format Problem      |   [XXX](-)     |
## Caractéristiques techniques
ASCII Grid n'est pas un format compact, l'encodage textuel le rend plus volumineux que ses concurrents binaires comme GeoTIFF ou NetCDF. De plus il n'existe pas de mécanisme de compression intégré (CPO-COM).

ASCII Grid est un format simple dans sa structure et sans compression (CPO-SIM). Il est lisible par les humains dans un éditeur de texte (CPO-TRA). 

L'utilisation cartographique du format nécessite le recourt à des fichiers additionnels pour spécifier la correspondance entre la grille et le système de référence (donc les unités de mesure employées). (CPO-AUT)

ASCII Grid ne dispose d'aucune fonctionnalité native pour protéger les données (CPO-PRO). Le format texte est sensible à l'erreur humaine et ASCII grid ne prévoit pas de mécanismes pour ignorer les sections corrompues. (CPO-ROB)

## Métadonnées internes
La structure des métadonnées internes est décrite dans la section contenu. 

Les métadonnées internes renseignent sur la structuration de la matrice décrite dans un espace géométrique. Elle ne peuvent pas par exemple pas décrire de système de référence ou d'unités associées. 

Les métadonnées géographiques peuvent être apportées au SIG par un fichier textuel .prj qui utilise le format WKT (Well-Known Text) pour décrire le système de référence ou un World file. A défaut, le système de référence doit être indiqué manuellement au SIG à partir d'autres métadonnées. 

D'autres métadonnées se rapportant à chaque cellule de la grille, comme la source des données, peuvent se trouver dans des fichiers shapefile ou GeoTIFF formant des maillages superposables au fichier ASCII Grid en SIG. 


## Outils connus par la BnF

• Caractérisation : GDAL avec la commande « gdalinfo » donne l'en-tête du fichier, qui est également accessible avec un simple éditeur de texte. 

• Validation : GDAL avec la commande gdal_translate permet de tester la validité d'un fichier mais ne rapporte que la première erreur trouvée. 

• Édition : l'édition et la production de fichiers ASCII Grid est faite à partir de [systèmes d'information géographique](https://fr.wikipedia.org/wiki/Liste_des_logiciels_SIG). La bibliothèque open source [GDAL](https://gdal.org/) gère également l'ensemble des formats matriciels ou vectoriels géographiques, dont ASCII Grid. Cependant, un éditeur de texte peut aussi en permettre l'édition. 

## Usage ou présence dans les collections de la BnF
La BnF reçoit par dépôt légal le modèle numérique de terrain de l'IGN au format ASCII Grid (éditions à partir de 2018). 