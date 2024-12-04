# Shapefile (SHP) ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description
Le Shapefile, Esri Shapefile ou SHP (d'après l'extension d'un de ses fichiers) est un format cartographique vectoriel et binaire développé par Esri pour son Système d'information géographique [ArcView GIS](https://en.wikipedia.org/wiki/ArcView_3.x) version 2.x [en 1994](https://gisuser.com/2007/06/esri-arcinfo-arcgis-arcview-25-years-in-the-making-a-time-line/). Esri en publie une spécification stable, ouverte et libre d'utilisation.(CPO-DOC) (CPO-LIB) (CPO-STAB). 

Le format est largement adopté à tous les stades du cycle de la donnée. Il permet de constituer des bases et jeux de données géographiques associant des valeurs sémantiques à des points, des lignes et des polygones. Il ne décrit cependant pas la topologie des objets, certaines géométries complexes et connaît des limitations de volume (4 Go), pour les noms (10 caractères) et nombre d'attributs (25) ainsi que de taille des textes (250 caractères). (CPO-EXP)  

Pour la préservation ses handicaps sont l'expressivité . Ses avantages sont la simplicité, la stabilité et la transparence.     

## Sociabilité
Le Shapefile, malgré l'apparition régulière de concurrents, demeure massivement utilisé à travers le monde pour constituer des bases de données géographiques de toutes thématiques. Les agences nationales de cartographie, même si elles proposent souvent des formats alternatifs, continuent à diffuser leurs produits en Shapefile, par exemple les bases topographiques de l'IGN française, du BKG allemand ou de l'OFTS suisse. Le format est également utilisé pour constituer des métadonnées géographiques d'autres types de documents (images, bases matricielles). 

En préservation numérique, le SHP est largement cité dans la recension de l'OPF des formats recommandés par les institutions participantes. [à revoir quand le site ne sera plus down] Il est l'un des quatre formats cartographiques vectoriels préféré par la Bibliothèque du congrès. Il n'est en revanche pas le format d'archivage de l'IGN française qui dispose de son propre format. (CPO-SOC)  

Le format est pris en charge par les principaux Systèmes d'information géographique, notamment QGIS et ARCGIS. Il est lu par [la bibliothèque GDAL](https://gdal.org/en/latest/drivers/vector/shapefile.html) (CPO-OUT)

## Relations à d’autres formats
Le format Shapefile consiste en l'association de plusieurs fichiers dont un fichier "principal" .shp qui n'est pas autonome. Cette fiche décrit cet ensemble et non le seul composant .shp (géométries des objets). 

Le fichier .dbf est fondé sur le format [dBASE](https://www.loc.gov/preservation/digital/formats/fdd/fdd000325.shtml) créé dans les années 1980.  

## Versions
Esri publie [une spécification](https://www.esri.com/content/dam/esrisites/sitecore-archive/Files/Pdfs/library/whitepapers/pdfs/shapefile.pdf) datée de 1998. Il n'est pas fait mention d'une version précédente mais la création de nouveaux composants optionnels (extensions) a été progressive). Le SHP n'est pas un standard OGC. 

## Contenu (pour un format conteneur) / Conteneur (pour un format de flux ou « codec »)
Dans un Shapefile tous les fichiers possèdent le même nom et une extension différente. 

Trois fichiers sont obligatoires pour constituer un Shapefile : 

- Le fichier "principal" ("main file") .shp qui contient les géométries des objets. 

- Le fichier dBASE .dbf, une table qui stocke les informations attributaires dans le même ordre que les géométries, ordre qui assure la correspondance entre attributs et géométries (la sémantique des objets). 

- Le fichier d'index des géométries .shx qui contient les positions exactes de chaque géométrie dans le .shp et permet d'y accéder rapidement. 

D'autres fichiers sont facultatifs : 

Métadonnées : 

- .prj : stocke le système de coordonnées de référence dans le format [Well-known text (WKT)](https://en.wikipedia.org/wiki/Well-known_text_representation_of_coordinate_reference_systems)

- shp.xml : métadonnées XML sur le Shapefile (nom, thématique du SHP, projection, structure des données, source des données...). 

- .cpg : encodage des caractères  

Index spatiaux : 

- .sbn et .sbx : les parties 1 et 2 d'un index spatial qui permet, par exemple, de trouver rapidement des objets dans une zone donnée. 

- .fbn et .fbx : index spatiaux en lecture seule. 

- ixs et .mxs : index de géocodage et optimisation de recherches spatiales. 

- .qix : un index spatial basé sur un quadtree pour diviser les géométries en fonction de leur position géographique. Généré notamment par GDAL. 

Index attributaires 

- .atx : un index attributaire pour optimiser les recherches dans le fichier .dbf 

- .ain et .aih : index attributaires liés à un champ actif particulier dans le .dbf. 




et LYR ??? personne en parle, pas dans le format ? => utilisé par arcgis mais polyvalent

## Organisme de maintenance et documentation de référence
La spécification est publiée par Esri sur son site et [archivée](https://web.archive.org/web/20241001021119/https://www.esri.com/content/dam/esrisites/sitecore-archive/Files/Pdfs/library/whitepapers/pdfs/shapefile.pdf). Il n'y a pas d'évolution. Le Shapefile n'est pas un standard OGC. 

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