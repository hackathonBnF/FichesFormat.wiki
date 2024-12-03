# GeoTIFF ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description
GeoTIFF est un format cartographique standardisé et ouvert (CPO-LIB) de métadonnées géographiques embarquées dans un fichier [TIFF](https://github.com/hackathonBnF/FichesFormat/wiki/TIFF) 6.0 conforme. 

Développé au début des années 1990, sa version stabilisée date de 1995. Il est devenu un standard de l’Open Geospatial Consortium (OGC) en 2019 (CPO-STA) (CPO-DOC). Il tire parti du caractère ouvert et extensible du format TIFF sur lequel il est fondé.

Le format GeoTIFF est utilisé pour constituer des documents cartographiques de types distincts dans des domaines variés. D'une part des images, nées-numériques (cartes statiques) et issues de la télédétection (notamment orthophotographies). D'autre part des bases de données géographiques, pour représenter les phénomènes continus en topographie (modèles d’élévation), sciences de la terre, de l’environnement, économie, sciences sociales et démographie. Il peut encoder des valeurs radiométriques ou sémantiques sur plusieurs bandes. (CPO-EXP)

## Sociabilité
Le GeoTIFF est un format de publication très répandu parmi les agences nationales de cartographie (IGN et SHOM en France, BGK, USGS) pour les cartes statiques. Pour la diffusion des orthophotographies, l’IGN espagnole, Ordnance Survey et l’OFTS utilisent un sous type du GeoTIFF, le Cloud optimized GeoTIFF. [L’IGN a annoncé en 2024 que GeoTIFF serait utilisé pour diffuser ses modèles d’élévation issus du LIDAR. ](https://geoservices.ign.fr/actualites/202409-premiers-modeles-numeriques-lidar-hd). Il est déjà utilisé par le BKG et l'USGS à cette fin. GeoTIFF est également le support de nombreuses bases thématiques, comme celle de la [démographie européenne](https://www.eea.europa.eu/data-and-maps/data/population-density-disaggregated-with-corine-land-cover-2000-2/population-density-grid-geotiff-format), ou de l'occupation des sols [Corine Land Cover](https://land.copernicus.eu/en/products/corine-land-cover/clc2018).   

GeoTIFF est le format choisi par l’IGN pour l’archivage de ses cartes statiques. Il est également le seul format matriciel cartographique à bénéficier d’un très large consensus dans la communauté de préservation comme le montre un [sondage international de l’OPF (2023).](https://openpreservation.org/resources/member-groups/international-comparison-of-recommended-file-formats/) Il est le seul format préféré par la LoC pour tous les documents matriciels géoréférencés. Cependant, compte tenu des nombreux usages documentaires du GeoTIFF, cette préférence pour le format n’indique pas les cas précis dans lesquels les institutions concernées le plébiscitent. (CPO-SOC)

Enfin le GeoTIFF est pris en charge par les systèmes d’information géographique dominant le marché, QGIS et ARCGIS. La bibliothèque GDAL permet de le lire.(CPO-OUT).

## Relations à d’autres formats
Le format est une spécialisation du format [TIFF](https://github.com/hackathonBnF/FichesFormat/wiki/TIFF) 6.0.

Le format possède un sous-type, [Could Optimized GeoTIFF (COG),](https://www.ogc.org/fr/publications/standard/ogc-cloud-optimized-geotiff/) destiné au stockage sur un serveur web : il permet de ne consulter que les données du fichier demandées par des requêtes HTPP, au lieu de le décharger dans son entier. 

Le format est utilisé dans le format GeoJP2 pour géoréférencer un fichier JPEG2000.

## Versions
Sa dernière version est la version 1.1 publiée en 2019 par l’OGC. Cependant elle n’apporte que des modifications mineure par rapport à la version 1.0 de2000. [Il s’agit de permettre l'utilisation des systèmes de référence qui ont été inclus dans le registre EPSG](https://docs.ogc.org/is/19-008r4/19-008r4.html#_scope) qui datait des discussions sur la version 1.0 en 1995. La norme GeoTIFF de l'OGC est donc rétrocompatible avec la version 1.0.

## Contenu 
GeoTIFF utilise uniquement six tags TIFF pour enregistrer l'information géographique : [33550, 34264, 33922, 34735, 34736, et 34737](https://www.loc.gov/preservation/digital/formats/content/tiff_tags.shtml). Le tag 3735, « GeoKeyDirectoryTag », contient des « Geokeys » qui permettent de décrire les informations de projection avec un niveau d’abstraction supplémentaire par rapport à un tag TIFF.

**Tags géographiques du GeoTIFF**
|Nom du tag géographique 	|Numéro	|Description|
| :-----------| :------------- |:------------- |
|ModelPixelScaleTag	|33550	|Taille des pixels en degrés si coordonnées géographiques ou mètres/pieds si projection.|
|ModelTiePointTag	|33922	|Correspondance entre un pixel de l'image et ses coordonnées géographiques ou projetées.|
|ModelTransformationTag	|34264	|Matrice de transformation complète pour des transformations complexes que les deux premiers tags ne gèrent pas.| 
|GeoKeyDirectoryTag	|34735	|Paramètres descriptifs de l’image et de sa localisation, contient les GeoKeys.|
|GeoDoubleParamsTag	|34736	|Stocke des valeurs numériques de haute précision (double) nécessaires pour certaines GeoKeys.|
|GeoAsciiParamsTag	|34737	|Permet de décrire des valeurs de métadonnées textuelles comme des descriptions de systèmes ou des noms d'unités.|

**Clés géographiques du tag GeoKeyDirectoryTag**
|Nom de la Geokey	|Numéro	|Description|
| :-----------| :------------- |:------------- |
|GTModelTypeGeoKey	|1024	|Type du système de coordonnées (projeté ou non).|
|GTRasterTypeGeoKey	|1025	|Définit si les pixels sont référencés par leur centre ou leur coin supérieur gauche.|
|GTCitationGeoKey	|1026	|Libellé textuel explicite relatif à l'ensemble du système de coordonnées.|
|GeographicTypeGeoKey	|2048	|Code du système géodésique EPSG|
|GeogCitationGeoKey	|2049	|Libellé textuel relatif au système géodésique (datum, ellipsoïde).|
|GeogAngularUnitsGeoKey	|2054	|Unité angulaire utilisée (degré, radian, etc.).|
|ProjectedCSTypeGeoKey	|3072	|Code EPSG décrivant le système de coordonnées projetées.|
|PCSCitationGeoKey	|3073	|Libellé textuel relatif au système de coordonnées projetées.|
|ProjLinearUnitsGeoKey	|3076	|Unité linéaire utilisée (mètre, pied, etc.).|

(Tableaux adaptés de la description des tags et clés utilisés par l'IGN pour GeoJP2, complétés par la spec 1.0 du GeoTIFF). 
 
Comme TIFF, GeoTIFF est extensible et peut donc contenir des extensions ou des IFD propriétaires. Cette pratique est néanmoins déconseillée par la spécification elle-même.

## Organisme de maintenance et documentation de référence
Le standard GeoTIFF dispose d'[un site officiel](https://trac.osgeo.org/geotiff). Le format est maintenu par l'Open Geospatial Consortium qui publie [sa spécification](http://web.archive.org/web/20240816050518/https:/docs.ogc.org/is/19-008r4/19-008r4.html). La version 1.0 est aussi [archivée.](https://web.archive.org/web/20240225085847/http:/geotiff.maptools.org/spec/geotiffhome.html)

## Identifiants
On indiquera dans cette section le(s) identifiant(s) correspondant au format dans les registres de formats [_Sustainability of Digital Formats_](https://www.loc.gov/preservation/digital/formats/)  de la Bibliothèque du Congrès, [Wikidata](https://www.wikidata.org/), [PRONOM](http://www.nationalarchives.gov.uk/PRONOM/) de _The National Archives_ et le wiki [_Just Solve the File Format Problem_](http://fileformats.archiveteam.org).

|  Registre   | Identifiant    |
| :-----------| :------------- |
| Wikidata   |  [Q1502796](https://www.wikidata.org/wiki/Q1502796)    |
| Bibliothèque du Congrès  |    [fdd000279](https://www.loc.gov/preservation/digital/formats/fdd/fdd000279.shtml)   |
| PRONOM     |  [fmt/155](https://www.nationalarchives.gov.uk/PRONOM/fmt/155) _L'entrée est signalée comme peu détaillée._    |
| Just Solve the File Format Problem  |   [GeoTIFF](http://fileformats.archiveteam.org/wiki/GeoTIFF)     |
## Caractéristiques techniques
On décrira ici les caractéristiques techniques ayant un impact sur la durabilité des données, en particulier sur les critères de **compacité** (CPO-COM, notamment le ou les algorithme(s) de compression disponibles), **simplicité** (CPO-SIM), **mécanismes de protection** (CPO-PRO), **robustesse** (CPO-ROB), **transparence** (CPO-TRA) et **indépendance / autonomie** (CPO-AUT).

L’algorithme de compression Lempel-Ziv-Welch (LZW), sans pertes est en général utilisé par les agences nationales de cartographie.  
La bibliothèque logicielle GDAL citée plus bas publie [un corpus d'exemples de fichiers GeoTIFF](https://download.osgeo.org/geotiff/samples/).

## Outils connus par la BnF

* **Caractérisation** : le [module TIFF de JHOVE](https://jhove.openpreservation.org/modules/tiff/) liste l'ensemble des tags GeoTIFF présents dans le fichier. GDAL avec la commande « gdalinfo » donne des informations moins complètes sur l’image TIFF mais un rapport plus détaillé que JHOVE sur les données géographiques.
* **Validation** : le [module TIFF de JHOVE](https://jhove.openpreservation.org/modules/tiff/) reconnaît la présence des _tags_ GeoTIFF et l'identifie comme un profil de TIFF. _Note : on relève des bogues lors de la validation de certains fichiers GeoTIFF avec les versions de JHOVE antérieures à 1.24._Une conversion dans GDAL du fichier peut indiquer des erreurs dans sa formation. FME est une solution payante de validation des formats géographiques. 
* **Édition** : l'édition et la production de fichiers GeoTIFF est faite à partir de [systèmes d'information géographique](https://fr.wikipedia.org/wiki/Liste_des_logiciels_SIG). La bibliothèque logicielle _open source_ [libgeotiff](https://github.com/OSGeo/libgeotiff), bâtie sur libtiff, permet de lire et d'écrire des tags GeoTIFF dans les fichiers TIFF. La bibliothèque _open source_ [GDAL](https://gdal.org/) gère également l'ensemble des formats matriciels ou vectoriels géographiques, dont GeoTIFF. Enfin, [à partir de sa version 2.10.24, nommée « version cartographe »](https://linuxfr.org/news/gimp-2-10-24-version-cartographe), le logiciel libre GIMP est capable d'importer les _tags_ TIFF spécifiés par GeoTIFF.

On mentionnera  si l'une des versions de l'outil est préférable à une autre.
## Usage ou présence dans les collections de la BnF
Cette section décrit le ou les usage(s) majoritaire(s) du format à la BnF, et signale dans quels cas des fichiers de ce format ont intégré les collections de l'établissement.

Depuis 2024, la BnF conserve une collection d’images cartographiques en GeoTIFF, le Plan IGN, issue du dépôt légal.  