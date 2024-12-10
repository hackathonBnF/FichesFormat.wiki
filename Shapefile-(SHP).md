# Shapefile (SHP) ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description
Le Shapefile, Esri Shapefile ou SHP est un format cartographique vectoriel et binaire développé par Esri pour son Système d'information géographique [ArcView GIS](https://en.wikipedia.org/wiki/ArcView_3.x) version 2.x [en 1994](https://gisuser.com/2007/06/esri-arcinfo-arcgis-arcview-25-years-in-the-making-a-time-line/). Esri en publie une spécification stable, ouverte et libre d'utilisation. (CPO-DOC) (CPO-LIB) (CPO-STAB). 

Le format est largement adopté à tous les stades du cycle de la donnée. Il permet de constituer des bases et jeux de données géographiques associant des valeurs sémantiques à des points, des lignes et des polygones. Il ne décrit cependant pas la topologie des objets et certaines géométries complexes. Il connaît aussi des limitations de volume (2 Go pour .shp et .dbf), nombre d'attributs (25) et pour le nombre de caractères des noms (10) et des textes (250). (CPO-EXP)  

Pour la préservation ses handicaps sont la compacité, l'expressivité et la robustesse. Ses avantages sont la sociabilité, la simplicité et la stabilité.     

## Sociabilité
Le Shapefile, malgré l'apparition régulière de concurrents, demeure massivement utilisé à travers le monde pour constituer des bases de données géographiques de toutes thématiques. Les agences nationales de cartographie, même si elles proposent souvent des formats alternatifs, continuent à diffuser leurs produits en Shapefile, par exemple les bases topographiques de l'IGN française, du BKG allemand ou de l'OFTS suisse. Le format est également utilisé pour fournir des métadonnées géographiques d'autres types de documents (images, bases matricielles). 

En préservation numérique, le SHP est accepté par dix institutions répondantes à [l'enquête de l'OPF sur les formats recommandés](https://openpreservation.org/news/new-community-resource-international-comparison-of-recommended-file-formats/). Il est l'un des quatre formats cartographiques vectoriels préféré par la Bibliothèque du congrès. Il n'est en revanche pas le format d'archivage de l'IGN française qui dispose de son propre format. (CPO-SOC)  

Le format est pris en charge par les principaux Systèmes d'information géographique, notamment QGIS et ARCGIS. Il est lu par [la bibliothèque GDAL](https://gdal.org/en/latest/drivers/vector/shapefile.html) (CPO-OUT)

## Relations à d’autres formats
Le format Shapefile consiste en l'association de plusieurs fichiers dont un fichier "principal" .shp qui n'est pas autonome. Cette fiche décrit cet ensemble et non le seul composant .shp (géométries des objets). 

Le fichier .dbf est fondé sur le format [dBASE](https://www.loc.gov/preservation/digital/formats/fdd/fdd000325.shtml) créé dans les années 1980.  

## Versions
Esri publie [une spécification](https://www.esri.com/content/dam/esrisites/sitecore-archive/Files/Pdfs/library/whitepapers/pdfs/shapefile.pdf) datée de 1998. Il n'est pas fait mention d'une version précédente mais la création de nouveaux composants optionnels (extensions) a été progressive). Le SHP n'est pas un standard OGC. 

## Contenu (pour un format conteneur) / Conteneur (pour un format de flux ou « codec »)
Dans un Shapefile tous les fichiers possèdent le même nom et une extension différente. 


**1. Fichiers obligatoires dans un Shapefile :**

- **.shp** : le fichier "principal" ("main file") qui contient les géométries des objets. 

- **.dbf** : le fichier dBASE, une table qui stocke les informations attributaires dans le même ordre que les géométries, ordre qui assure la correspondance entre attributs et géométries (la sémantique des objets). 

- **.shx** : le fichier d'index des géométries  qui contient les positions exactes de chaque géométrie dans le .shp et permet d'y accéder rapidement. 


**2. Fichiers facultatifs dans un Shapefile:**

_**Métadonnées :**_

- **.prj**: stocke le système de coordonnées de référence dans le format [Well-known text (WKT)](https://en.wikipedia.org/wiki/Well-known_text_representation_of_coordinate_reference_systems)

- **shp.xml** : métadonnées XML sur le Shapefile (nom, thématique du SHP, projection, structure des données, source des données...). 

- **.cpg** : encodage des caractères  

Les fichiers .lyr (layer file), de symbologie (sémiologie graphique), qui peuvent être associés à un répertoire Shapefile  ne ressortent pas du format lui-même mais sont issus du SIG ArcGis (aussi lus par QGIS). 

_**Index spatiaux :**_

- **.sbn et .sbx** : les parties 1 et 2 d'un index spatial qui permet, par exemple, de trouver rapidement des objets dans une zone donnée. 

- **.fbn et .fbx** : index spatiaux en lecture seule. 

- **.ixs et .mxs** : index de géocodage et optimisation de recherches spatiales. 

- **.qix** : un index spatial basé sur un quadtree pour diviser les géométries en fonction de leur position géographique. Généré notamment par GDAL. 

_**Index attributaires**_ 

- **.atx** : un index attributaire pour optimiser les recherches dans le fichier .dbf 

- **.ain et .aih** : index attributaires liés à un champ actif particulier dans le .dbf. 


## Organisme de maintenance et documentation de référence
La spécification est publiée par Esri sur son site et [archivée](https://web.archive.org/web/20241001021119/https://www.esri.com/content/dam/esrisites/sitecore-archive/Files/Pdfs/library/whitepapers/pdfs/shapefile.pdf). Il n'y a pas d'évolution. Le Shapefile n'est pas un standard OGC. 

## Identifiants
Extension(s) : .shp, .shx, .dbf

Type(s) MIME : si la fiche décrit un format de fichiers (et non un format de flux, audio ou vidéo en particulier), on indique ici le(s) types MIME, en signalant leur caractère officiel (inscrit à l'IANA) ou non.

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q278934](https://www.wikidata.org/wiki/Q278934)    |
|   Bibliothèque du Congrès  |    [fdd000280](https://www.loc.gov/preservation/digital/formats/fdd/fdd000280.shtml)   |
| PRONOM        |   [x-fmt/235/](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=328)     |
| Just Solve the File Format Problem      |   [Shapefile](http://fileformats.archiveteam.org/wiki/Shapefile)     |
## Caractéristiques techniques
Quand les jeux de données dépassent plusieurs Mo, le Shapefile est beaucoup [moins compact que ses concurrents Geopackage et GeoJSON](https://si.ecrins-parcnational.com/blog/2020-02-geojson-shapefile-geopackage.html). Il est plus performant sur les jeux de données de quelques Ko. (CPO-COM).

Le Shapefile a une structure [simple](https://mastodon.social/@EvenRouault/113197863764227212) avec des spécifications courtes. La segmentation des Shapefile facilite l'identification des ses composants mais la pluralité des fichiers induit un risque dans le transfert de l'information. De plus le Shapefile est un format binaire dépendant de logiciels SIG pour son interprétation. (CPO-SIM) (CPO-TRA)

Les fichiers non-obligatoires du Shapefile sont très souvent utilisés pour fournir des informations cartographiques fondamentales comme la projection. (CPO-AUT)

Le Shapefile ne dispose d'aucune fonctionnalité native pour protéger les données (CPO-PRO). Il ne comporte pas de fonction pour garantir l'intégrité des données, ignorer des sections corrompues pou parer la perte d'un fichier constitutif. (CPO-ROB)

## Métadonnées internes
En-têtes du .shp et du .shx (identiques) : codé sur 100 octets, contient la taille du fichier, le type de géométries utilisées et les coordonnées minimales et maximales en X, Y et Z. 

En-tête du .dbf : date de mise à jour des données et nombre d'enregistrements du fichier. 

Les seules métadonnées internes des fichiers obligatoires ne permettent pas d'embarquer des informations cartographiques fondamentales comme la projection ou la source des données. Elles peuvent cependant intégrer les fichiers additionnels. 

## Outils connus par la BnF

• Caractérisation : OGR avec la commande « ogrinfo -al -so "chemin fichier .shp" » donne des informations sur une une couche en analysant les fichiers liés au .shp pointé. "-al" donne des informations détaillées sans extraire toutes les coordonnées des objets ("-so"). 

Il est possible d'exécuter la même opération dans un répertoire contenant plusieurs couches (une par sous-dossier) avec la commande : 

for /r "chemin du répertoire" %f in (*.shp) do ogrinfo -al -so "%f". 

"For /r" cherche dans tous les répertoires les fichiers .shp (" %f in (*.shp) ") et leur applique la fonction précédente (" ogrinfo -al -so "%f" ")

• Validation : QGIS dispose d'un outil de validation des géométries. FME est une solution payante. 

• Édition : l'édition et la production de fichiers Shapefile est faite à partir de [systèmes d'information géographique](https://fr.wikipedia.org/wiki/Liste_des_logiciels_SIG). La bibliothèque open source [GDAL](https://gdal.org/) gère également l'ensemble des formats matriciels ou vectoriels géographiques, dont Shapefile. 

## Usage ou présence dans les collections de la BnF
La BnF reçoit par dépôt légal la base de données topographique, la base de donnée cartographique historique, la base de donnée forestière et le plan parcellaire édités par l'IGN en Shapefile (éditions à partir de 2010). 