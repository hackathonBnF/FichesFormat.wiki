# S-57 ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description
Le format S-57 ou IHO S-57 (ENC) est la norme de l’Organisation hydrographique internationale (OHI, IHO) pour le transfert des données hydrographiques numériques dont la première version [date de 1992](https://www.admiralty.co.uk/news/s-57-s-101-explaining-iho-standards-ecdis ). Elle définit un format cartographique vectoriel et binaire pour les cartes marines numériques vectorielles ou ENC (Electronic Navigational Chart). Leur affichage obéit à la norme S-52 de l’OHI. Les spécifications sont ouvertes, maintenues et publiées par l'OHI (CPO-DOC). La version 3.1 en vigueur est inchangée depuis 2000. (CPO-STA)

Cependant, la validation de cartes officielles ressort des autorités hydrographiques (CPO-LIB). Il s'agit en France les autorités du Service Hydrographique et Océanographique de la Marine (Shom) pour les eaux maritimes et littorales et Voies navigables de France pour les eaux intérieures. 

S-57 est le format unique pour les cartes marines électroniques officielles. Elles sont obligatoires à bord des navires de marchandises de plus de 3 000 tonneaux de jauge brute (GT) et des navires de passagers de plus de 500 GT depuis la mise à jour en 2011 de la convention de 1974 pour la sécurité en mer [(SOLAS, Safety of Life at Sea)](https://www.imo.org/en/OurWork/Safety/Pages/ElectronicCharts.aspx). Pour ces catégories de navires la possession de cartes marines imprimées ou matricielles (Raster navigational chart, RNC) n’est plus suffisante. Pour la plaisance, des éditeurs privés (Navionics, C-MAP, OpenSeaMap) diffusent des cartes vectorielles hors S-57 adaptées aux ECS (Electronic Chart Systems) [dont les formats peuvent être propriétaires](https://www.nautic-way.com/fr/content/28-differences-entre-les-cartes-marines-raster-et-les-cartes-marines-vectorielles-toutes-les-explications) (CPO-EXP)  

Pour la préservation ses handicaps sont...... Ses avantages sont.......     

## Sociabilité
Le niveau d’adoption du format est mondial avec un champ d’exclusivité dans une activité économique majeure mais la communauté d’experts producteurs est restreinte (CPO-SOC). 

Différentes communautés d’utilisateurs peuvent être distinguées : 
- Les producteurs d’ENC, hydrographes : communauté d’experts du format limitée aux cartographes du cercle des pays éditeurs (le UKHO assure la cartographie pour plus de 70 pays et le SHOM pour 14 pays. ) 
- Les professionnels de la navigation maritime : communauté large d’experts de l’utilisation des ENC à travers les ECDIS. 
- Les usagers de systèmes d’information géographiques : ils peuvent être amenés à récupérer l’information géographique de référence des ENC pour la réutiliser dans un format générique, ce qui implique une connaissance du format. 

En préservation, le S-57 est le format préféré par les Archives nationales des États-Unis pour les cartes vectorielles de navigation dans leur [plan de préservation des cartes marines numériques](https://github.com/usnationalarchives/digital-preservation/blob/master/Digital_Preservation_Record_Categories/NARA_PreservationActionPlan_NavigationalCharts.md). 

Le niveau de support logiciel et matériel (CPO-OUT) du format est bon même si les SIG génériques ne permettent pas tous sa prise en charge.    

A bord des bateaux où les ENC sont obligatoires leur lecture doit se faire sur une console ECDIS (Electronic Chart Display and Information System) [conforme aux normes de l’Organisation maritime internationale (OMI)](https://iho.int/fr/normes-en-vigueur). [Elles permettent d’afficher de manière interactive les informations de l’ENC](https://en.wikipedia.org/wiki/Electronic_navigational_chart#ECDIS), celles relatives à la position, au cap et à la vitesse du navire et, éventuellement, d'autres capteurs de navigation (radar, sonar, NAVTEX pour la météo et AIS pour l’échange avec d’autres navires). La combinaison de l’ENC et de l’ECDIS particulier d’un navire forme le System Electronic Navigational Chart (SNEC). 

Le S-57 peut être lu par des ECS, non conformes à la norme ECDIS, destinés à la plaisance [(chartplotter ou traceur)](https://fr.wikipedia.org/wiki/Chartplotter). Il existe également des logiciels libres permettant d’afficher les ENC conformément à la norme S-52 sur des ordinateurs de bureau ([SeeMyENC](https://www.sevencs.com/products/software-downloads/ ) et [OpenCPN](https://opencpn.org/OpenCPN/info/downloadopencpn.html)). Teledyne diffuse gratuitement [un visualiseur propriétaire S-57 et S-100](https://www.teledynecaris.com/en/products/easy-view/). En SIG, [une extension d’ArcMap affiche le S-57](https://www.esri.com/fr-fr/arcgis/products/s57-viewer?srsltid=AfmBOoq84U1aLl2AH_TvkrXyWb316yi9N1E8QbV3B_eHY4vMSBbA-8D2 ) mais il n’existe [pas d’équivalent pour QGIS](https://www.sigterritoires.fr/index.php/affichage-des-cartes-marines-s57-dans-qgis-3-x/). 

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