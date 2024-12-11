# GeoPackage (GPKG) ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description
GeoPackage, OGC GeoPackage ou GPKG est un format cartographique de données vectorielles et maillées, fondé sur SQLite et créé en 2014. Il est maintenu et standardisé par l'Open geospatial consortium (OGC) qui publie ses spécifications. (CPO-LIB) (CPO-DOC) (CPO-STAB). 

GeoPackage se prête à la constitution de plusieurs types de documents cartographiques numériques. Il permet l'encodage direct de bases de données géographiques vectorielles et la conteneurisation de collections d'images matricielles ou de tuiles vectorielles. Parmi les données SIG courantes seules les bases de données géographiques matricielles ne peuvent être embarquées. La possibilité d'extensions approuvées dans le standard permet d'accroître les fonctionnalités du format dans le temps. GeoPackage a été conçu pour dépasser les limitations en polyvalence, expressivité, compacité ou robustesse des formats existants, notamment le Shapefile. (CPO-EXP) 

Pour la préservation ses handicaps sont . Ses avantages sont 

## Sociabilité
Le format GeoPackage est d'un usage croissant pour la diffusion des base de données géographiques vectorielles. Des agences nationales de cartographie comme l'[IGN française](https://geoservices.ign.fr/bdtopo), [Ordnance Survey](https://www.ordnancesurvey.co.uk/products/os-mastermap-topography-layer#technical) ou [l'OFTS (SwissTopo)](https://www.swisstopo.admin.ch/fr/modele-du-territoire-swisstlm3d) l'ont adopté parmi les formats de diffusion de leur base de donnée topographique de référence. L'USGS l'utilise pour [diverses bases topographiques](https://apps.nationalmap.gov/datasets/). Le site Geofabrik propose désormais ses [imports d'OpenStreetMap en Geopackage](https://www.geofabrik.de/data/vector-data.html). 

En préservation numérique, le format est le seul qui soit préféré par la Bibliothèque du Congrès pour [toutes ses catégories de données](https://www.loc.gov/preservation/resources/rfs/geo-carto.html). Il figure également parmi les formats géographiques préférés par les Archives nationales des Etats-Unis. (CPO-SOC)  

Le format est pris en charge par les principaux Systèmes d'information géographique, notamment QGIS et ARCGIS. Il est lu par [la bibliothèque GDAL](https://gdal.org/en/latest/index.html) (CPO-OUT)

## Relations à d’autres formats
GeoPackage est fondé sur [la version 3 de la base de donnée SQLite](https://www.loc.gov/preservation/digital/formats/fdd/fdd000461.shtml) qiu porpose des fichiers de bases de données indépendants de leur environnement d'exploitation. 

Les fichiers [GeoPDF](https://www.loc.gov/preservation/digital/formats/fdd/fdd000522.shtml) peuvent contenir des GPKG.  

## Versions
La dernière version est la version 1.4 de 2024. Toutes les versions des spécifications sont disponibles sur le [site du GeoPackage](http://www.geopackage.org/) et sur [le site de l'OGC](https://www.ogc.org/fr/publications/standard/geopackage/). 

## Contenu (pour un format conteneur) / Conteneur (pour un format de flux ou « codec »)
**L'en-tête** décrit les caractéristiques de base de la grille  :

Paramètre | Description | Conditions requises
-- | -- | --
NCOLS | Nombre de colonnes de cellules | Nombre entier supérieur à 0.
NROWS | Nombre de lignes de cellules | Nombre entier supérieur à 0.
XLLCENTER ou XLLCORNER | Coordonnées X de l'origine (centre ou coin inférieur gauche de la cellule) | Correspond au type de coordonnée y.
YLLCENTER ou YLLCORNER | Coordonnées Y de l'origine (centre ou coin inférieur gauche de la cellule) | Correspond au type de coordonnée x.
CELLSIZE | Taille de cellule | Supérieur à 0.
NODATA_VALUE | Valeurs en entrée destinées à être des valeurs NoData dans le raster en sortie | Facultatif. La valeur par défaut est -9999.

**Les données** de la grille suivent l'ordre des informations données dans l'en-tête.

Exemple : 

ncols 480

nrows 450

xllcorner 378923

yllcorner 4072345

cellsize 30

nodata_value -32768

43 2 45 7 3 56 2 5 23 65 34 6 32 54 57 34 2 2 54 6 

35 45 65 34 2 6 78 4 2 6 89 3 2 7 45 23 5 8 4 1 62 ...

Interprétation : la grille contient 480 colonnes, 450 lignes, le coin inférieur gauche a pour coordonnées (378923, 4072345), les cellules mesurent 30 unités et la valeur -32768 dans une cellule représente une absence de valeur.  

## Organisme de maintenance et documentation de référence
La spécification est diffusée par Esri sur [son site](https://desktop.arcgis.com/fr/arcmap/latest/manage-data/raster-and-images/esri-ascii-raster-format.htm). présent dans IA en anglais mais pb d'affichage. 

La structure très simple du fichier est également décrite sur [Wikipedia](https://web.archive.org/web/20240712040517/https://en.wikipedia.org/wiki/Esri_grid) ou le [site de la LoC](http://web.archive.org/web/20240625100635/https://www.loc.gov/preservation/digital/formats/fdd/fdd000421.shtml). Le squelette donné dans la section "contenu" ci-dessus, tiré des spécifications d'Esri, en est un résumé. 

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