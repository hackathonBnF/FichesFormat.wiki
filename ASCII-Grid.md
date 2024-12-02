ASCII Grid* ![Statut](https://img.shields.io/badge/-en_cours-yellow) 

## Description
ASCII Grid ou Esri ArcInfo ASCII Grid est la variante ASCII du format matriciel Esri grid développé en 1991 pour [la version 6.0 du Système d'information géographique ArcInfo d'Esri](https://en.wikipedia.org/wiki/ArcInfo#GRID). Les spécifications sont stables et ouvertes par Esri (CPO-LIB) (CPO-DOC) (CPO-STAB). 

Le format vise le transfert de données grâce à l'encodage ASCII. Très simple et stable, il décrit une matrice sous forme textuelle. ASCII Grid nécessite néanmoins l'usage de fichiers externes complémentaires pour compenser les limites des métadonnées internes (notamment pour stocker le systèmes de référence). Il permet de constituer des bases de données géographiques matricielles, associant des valeurs sémantiques aux cellules. (CPO-EXP)   

## Sociabilité
Le format ASCII Grid est utilisé pour la diffusion des modèles numériques de terrain, par exemple ceux  de l'IGN française, du Service Hydrographique et Océanographique de la Marine (bathymétrie), d'Ordnance Survey ou, par le passé, de l'USGS (Etats-Unis). Il est néanmoins de plus en plus éclipsé par l'usage d'autres formats, notamment le GeoTIFF. 

En préservation numérique, le format n'est pas cité dans la recension de l'OPF ni dans les formats recommandés par la LoC [(qui le documente)](https://www.loc.gov/preservation/digital/formats/fdd/fdd000421.shtml). Le format d'archivage de l'IGN française pour son MNT est le BIL (Band Interleaved by Line) 32 bits flottant, ASCII Grid étant beaucoup plus volumineux. (CPO-SOC)  

Le format est pris en charge par les principaux Systèmes d'information géographique, notamment QGIS et ARCGIS. Il est lu par [la bibliothèque GDAL](https://gdal.org/en/stable/drivers/raster/aaigrid.html) (CPO-OUT)

## Relations à d’autres formats
Esri Grid possède, à côté d'ASCII Grid, une variante binaire nommée [ESRI ArcInfo Grid](https://www.loc.gov/preservation/digital/formats/fdd/fdd000281.shtml), Arc/Info GRID ou Arc Grid dont l'extension est .adf.

## Versions
Esri publie [une spécification](https://desktop.arcgis.com/fr/arcmap/latest/manage-data/raster-and-images/esri-ascii-raster-format.htm) dans la documentation d'ArcMap 10.8 de 2020. 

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
On décrira ici les caractéristiques techniques ayant un impact sur la durabilité des données, en particulier sur les critères de **compacité** (CPO-COM, notamment le ou les algorithme(s) de compression disponibles), **simplicité** (CPO-SIM), **mécanismes de protection** (CPO-PRO), **robustesse** (CPO-ROB), **transparence** (CPO-TRA) et **indépendance / autonomie** (CPO-AUT).

ASCII Grid n'est pas un format compact, l'encodage textuel le rend plus volumineux que ses concurrents binaires comme GeoTIFF ou NetCDF. De plus il n'existe pas de mécanisme de compression intégré (CPO-COM).

ASCII Grid est un format simple dans sa structure et sans compression (CPO-SIM). Il est lisible par les humains dans un éditeur de texte (CPO-TRA). 

L'utilisation cartographique du format nécessite le recourt à des fichiers additionnels pour spécifier la correspondance entre la grille et le système de référence (donc les unités de mesure employées). (CPO-AUT)

ASCII Grid ne dispose d'aucune fonctionnalité native pour protéger les données (CPO-PRO). Le format texte est sensible à l'erreur humaine et ASCII grid ne prévoit pas de mécanismes pour ignorer les sections corrompues. (CPO-ROB)

## Métadonnées internes
La structure des métadonnées internes est décrite dans la section contenu. 

Les métadonnées internes renseignent sur la structuration de la matrice décrite dans un espace géométrique. Elle ne peuvent pas décrire de système de référence ou d'unités associées. 

Ces métadonnées sont en général apportées par un fichier textuel .prj qui utilise le format WKT (Well-Known Text) pour décrire le système de référence (comme le .prj d'un Shapefile). A défaut, le système de référence doit être indiqué manuellement au SIG à partir d'autres métadonnées. 


## Outils connus par la BnF
On cite dans cette section les outils que la BnF considère comme particulièrement utiles pour réaliser :
- la caractérisation ;
- la validation du format ;
- et, le cas échéant, la production ou la migration.

On précise si l'une des versions de l'outil est préférable à une autre.
## Usage ou présence dans les collections de la BnF
Cette section décrit le ou les usage(s) majoritaire(s) du format à la BnF, et signale dans quels cas des fichiers de ce format ont intégré les collections de l'établissement.