# GeoTIFF ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description
GeoTIFF est un format standardisé et ouvert (CPO-LIB) de métadonnées géographiques embarquées dans un fichier [TIFF](TIFF) 6.0 conforme.

Développé au début des années 1990, sa version stabilisée date de 1995 (CPO-STA). Il tire parti du caractère ouvert et extensible du format TIFF sur lequel il est fondé.

## Sociabilité
Le format GeoTIFF est utilisé pour partager des données cartographiques dans de nombreuses communautés liées aux études géospatiales et aux sciences de la Terre (CPO-OUT).

## Relations à d’autres formats
Le format est une spécialisation du format [TIFF](TIFF) 6.0.

## Versions

Sa version 1.0, publiée en 2000, est toujours celle en vigueur.

## Contenu 

GeoTIFF utilise uniquement six _tags_ TIFF pour enregistrer l'information géographique : [33550, 34264, 33922, 34735, 34736, et 34737](https://www.loc.gov/preservation/digital/formats/content/tiff_tags.shtml).

Comme [TIFF](TIFF), GeoTIFF est extensible et peut donc contenir des extensions ou des IFD propriétaires. Cette pratique est néanmoins déconseillée par la spécification elle-même.

## Organisme de maintenance et documentation de référence
Le standard GeoTIFF dispose d'[un site officiel](https://trac.osgeo.org/geotiff). Le format est maintenu par l'_Open Geospatial Consortium_ qui publie [sa spécification](http://docs.opengeospatial.org/is/19-008r4/19-008r4.html). _Quid de [ce document](http://geotiff.maptools.org/spec/geotiffhome.html) ?_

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

La bibliothèque logicielle GDAL citée plus bas publie [un corpus d'exemples de fichiers GeoTIFF](https://download.osgeo.org/geotiff/samples/).

## Outils connus par la BnF

* **Caractérisation** : le [module TIFF de JHOVE](https://jhove.openpreservation.org/modules/tiff/) liste l'ensemble des _tags_ GeoTIFF présents dans le fichier.
* **Validation** : le [module TIFF de JHOVE](https://jhove.openpreservation.org/modules/tiff/) reconnaît la présence des _tags_ GeoTIFF et l'identifie comme un profil de TIFF. _Note : on relève des bogues lors de la validation de certains fichiers GeoTIFF avec les versions de JHOVE antérieures à 1.24._
* **Édition** : l'édition et la production de fichiers GeoTIFF est faite à partir de [systèmes d'information géographique](https://fr.wikipedia.org/wiki/Liste_des_logiciels_SIG). La bibliothèque logicielle _open source_ [libgeotiff](https://github.com/OSGeo/libgeotiff), bâtie sur libtiff, permet de lire et d'écrire des tags GeoTIFF dans les fichiers TIFF. La bibliothèque _open source_ [GDAL](https://gdal.org/) gère également l'ensemble des formats matriciels ou vectoriels géographiques, dont GeoTIFF. Enfin, [à partir de sa version 2.10.24, nommée « version cartographe »](https://linuxfr.org/news/gimp-2-10-24-version-cartographe), le logiciel libre GIMP est capable d'importer les _tags_ TIFF spécifiés par GeoTIFF.

On mentionnera  si l'une des versions de l'outil est préférable à une autre.
## Usage ou présence dans les collections de la BnF
Cette section décrit le ou les usage(s) majoritaire(s) du format à la BnF, et signale dans quels cas des fichiers de ce format ont intégré les collections de l'établissement.