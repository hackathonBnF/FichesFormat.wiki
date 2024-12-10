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

En préservation, le S-57 est le format préféré par les Archives nationales des États-Unis pour les cartes vectorielles de navigation dans leur [plan de préservation des cartes marines numériques](https://github.com/usnationalarchives/digital-preservation/blob/master/Digital_Preservation_Record_Categories/NARA_PreservationActionPlan_NavigationalCharts.md). Il est jugé acceptable par les [Bibliothèques et archives du Canada](https://library-archives.canada.ca/eng/services/government-canada/information-disposition/managing-government-records/guidelines-information-management/Pages/guidelines-file-formats-enduring-value.aspx#t).

Le niveau de support logiciel et matériel (CPO-OUT) du format est bon même si les SIG génériques ne permettent pas tous sa prise en charge.    

A bord des bateaux où les ENC sont obligatoires leur lecture doit se faire sur une console ECDIS (Electronic Chart Display and Information System) [conforme aux normes de l’Organisation maritime internationale (OMI)](https://iho.int/fr/normes-en-vigueur). [Elles permettent d’afficher de manière interactive les informations de l’ENC](https://en.wikipedia.org/wiki/Electronic_navigational_chart#ECDIS), celles relatives à la position, au cap et à la vitesse du navire et, éventuellement, d'autres capteurs de navigation (radar, sonar, NAVTEX pour la météo et AIS pour l’échange avec d’autres navires). La combinaison de l’ENC et de l’ECDIS particulier d’un navire forme le System Electronic Navigational Chart (SNEC). 

Le S-57 peut être lu par des ECS, non conformes à la norme ECDIS, destinés à la plaisance [(chartplotter ou traceur)](https://fr.wikipedia.org/wiki/Chartplotter). Il existe également des logiciels libres permettant d’afficher les ENC conformément à la norme S-52 sur des ordinateurs de bureau ([SeeMyENC](https://www.sevencs.com/products/software-downloads/ ) et [OpenCPN](https://opencpn.org/OpenCPN/info/downloadopencpn.html)). Teledyne diffuse gratuitement [un visualiseur propriétaire S-57 et S-100](https://www.teledynecaris.com/en/products/easy-view/). En SIG, [une extension d’ArcMap affiche le S-57](https://www.esri.com/fr-fr/arcgis/products/s57-viewer?srsltid=AfmBOoq84U1aLl2AH_TvkrXyWb316yi9N1E8QbV3B_eHY4vMSBbA-8D2 ) mais il n’existe [pas d’équivalent pour QGIS](https://www.sigterritoires.fr/index.php/affichage-des-cartes-marines-s57-dans-qgis-3-x/). 

## Relations à d’autres formats
L’OHI a adopté en 2022 [la norme S-100](https://iho.int/iho_pubs/standard/S-100_Index.htm) destinée à remplacer la S-57 et les normes associées . Elle est conforme aux normes ISO 19000 sur l’information géographique et permettra l’interopérabilité avec les SIG. La norme S-101 pour les cartes électroniques, tout en conservant les principes du S-57, [comprend des modèles géométriques plus riches, une meilleure représentation des attributs complexes, facilite la mise à jour du catalogue des objets et intègre des règles de représentation qui remplacent la norme S-52](https://www.francis-fustier.fr/Glossaire/IHO_S-100.pdf ). Elle fera partie d’un ensemble intégrée de normes concernant par exemple également la surface bathymétrique (S-102) ou les courants de surface (S-111).

## Versions
1. Versions des spécifications

La version 1.0 date de 1992. La version 2.0 est antérieure à 94. 

La version 3.0 date de 1996. Par rapport à la version 2.0 elle comporte une implémentation binaire du format, en plus du format ASCII existant, le concept de cellule (une couverture territoriale, équivalente à une carte), un mécanisme de mise à jour révisé basé sur des identificateurs d'objets uniques et un modèle de données plus complet. Elle réorganise également le document en trois parties : introduction générale, modèle de données théorique et description de la structure des données. Les deux annexes contiennent le catalogue d'objets de la S-57 et les spécifications de produits (PS) pour différentes applications.

La version 3.1 de 2000, en vigueur, n’incorpore que de nouvelles valeurs d’attributs qui n’étaient pas présentes dans la 3.0. Aucun changement jusqu’à présent, les travaux concernent la S-100. 

2. Types d’ENC

2.1. ENC destinés à la navigation civile en mer, suivant la norme S-57 commune. 

- ENC dépourvus de mesures cryptage, au format S-57. Le Shom [vend les cartes qu’il produit au format S-57](https://diffusion.shom.fr/searchproduct/product/configure/id/207).

- [ENC cryptés](https://iho.int/fr/protection-des-donnees) selon la norme S-63 pour la diffusion des ENC par les centres de diffusion agréés par les autorités hydrographiques et l’OHI : Primar, ECC (Electronic Chart Centre) et le UKHO. La norme a été adoptée en 2002. 

2.3. Inland Electronic Navigational Chart (IENC) ou [« cartes électroniques de navigation au standard ECDIS Intérieur »](https://www.vnf.fr/vnf/services/cartes-electroniques-de-navigation-ecdis/) . 

Cartes nautiques au format S-57 destinées à la navigation dans les eaux intérieures (fleuves, rivières, canaux, lacs). La spécification actuelle de produit est la 2.4 . Elle sera remplacée par la norme [S-401](https://editions.openecdis.org/s-401) de la série de normes S-100 . Le logiciel SeeMyENC est recommandé par VNF pour lire sur PC les IENC. 

2.4. Additional Military Layer (AML)

[Cartes nautiques militaires au format S-57](https://www.admiralty.co.uk/defence/additional-military-layers) comportant des couches adaptées aux besoins des membres de l’OTAN. Le document « AML Implementation and Guidance Document » donne un tableau comparatif des couches ENC et AML. Différents états des spécifications AML sont appliqués suivant les pays (1.0, 2.0 ou 3.0). [Il existe depuis 2018 une spécification d’affichage des AML](https://assets.admiralty.co.uk/public/2022-06/20220322_NATO%20AML%20Handbook%20Edition%205.pdf?VersionId=in9okGHLWSu0hqMdO0ihTlNgWggo86hq), fondée sur la S-52, à destination des Warship ECDIS (WECDIS) mais elle n’est pas obligatoire. Le logiciel libre SeeMyENC lit les AML. Dans le cadre du développement des normes S-100, les AML seront comprises dans les normes S-500. 

## Contenu (pour un format conteneur) / Conteneur (pour un format de flux ou « codec »)

Les ENC se présentent obligatoirement sous forme d'un répertoire racine appelé ENC_ROOT dans lequel se trouve : 

1. Un ou plusieurs fichiers de donnée .000. Un fichier .000 contient toute la donnée géographique d’une édition de carte marine (cellule) et est autonome. Aucun autre fichier n’est nécessaire pour sa lecture dans un logiciel adapté. Les fichiers .001 etc sont des mises à jour. 

Les noms de fichiers obéissent à la structure suivante : 
CCPXXXXX.EEE
EEE = update number
XXXXX = individual cell code
P = navigational purpose
CC = producer code

2. Un seul fichier CATALOG : fichier de répertoire (table de contenu)  pointant vers un nombre défini de fichiers S-57 (.000) à charger ensemble dans le cas d’une livraison multiple . Le fichier est présent même si une seule carte est livrée. 

L’extension se rapporte la version du produit, 3.1 actuellement. 

3. Un fichier lisez-moi README.TXT en langage naturel. 

Le Shom place aussi dans ses livraisons un fichier de métadonnées XML au format ISOTC211 sur l’information géographique. 

L’ordre des données dans chaque ENC (nouvelle édition ou mise à jour) est fixe et suit une progression logique en matière d’information géographique, métadonnées internes puis données géométriques et sémantiques : 
Data set file > Data set general information record > Data set geographic reference record (for EN application profile) > Vector records > Isolated nodes (SG3D) > Isolated nodes (SG2D) > Connected nodes > Edges > Feature records > Meta features > Geo features (ordered from slave to master) > Collection features

## Organisme de maintenance et documentation de référence

1. L’organisme de maintenance du S-57 est [l’Organisation hydrographique internationale](https://iho.int/fr/) 

Les normes relatives aux **ENC** sont :
- La norme S-57 portant sur le modèle et la structure de données des ENC et ses appendices. 
- La norme S-52 portant sur l’affichage des ENC et ses appendices. 
- La norme S-58 portant sur la validation des ENC
- La norme S-63 portant sur le cryptage des ENC 

[Ces normes sont archivées](http://web.archive.org/web/20240814181910/https://iho.int/uploads/user/pubs/standards/s-57/31ApAch1.pdf)

2. L’organisme de maintenance des **IENC** est le Inland ENC Harmonization Group [(IEHG)](https://ienc.openecdis.org/about-iehg). Les spécifications relatives à la version 2.4 en vigueur (dont affichage) sont disponibles mais [à archiver](https://editions.openecdis.org/standard-iecdis/standard-2.4) 

3. L’organisme de maintenance des **AML** est le United Kingdom Hydrographic Office (UKHO), équivalent britannique Shom. [Les spécifications de toutes les versions utilisées et un guide des AML sont archivées](https://web.archive.org/web/20241202114541/https://www.admiralty.co.uk/defence/additional-military-layers)

## Identifiants
Extension(s) : .000, 0.001 etc. 

Type(s) MIME :

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q29644051](https://www.wikidata.org/wiki/Q29644051)    |
|   Bibliothèque du Congrès  |    [-](-)   |
| PRONOM        |   [fmt/1935/](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=2796)     |
| Just Solve the File Format Problem      |   [XXX](-)     |

## Caractéristiques techniques
Le S-57 est très compact (CPO-COM). Un ENC pèse entre 500 et 3000 Ko. La National Oceanic and Atmospheric Administration (NOAA), équivalent américain du Shom, propose un convertisseur d’ENC dans deux formats SIG (Shapefile et ESRI Geodatabase) et trois formats CAO . Il permet de dresser une comparaison avec d’autres formats de données géographiques vectorielles (exemple avec US4GA11M, Doboy Sound to Fernandina). Le S-57 est deux fois plus léger que la GDB, dix fois plus que le SHP et vingt fois plus que le DXF. [Le SHP est pourtant déjà un format compact pour des fichiers peu volumineux](https://si.ecrins-parcnational.com/blog/2020-02-geojson-shapefile-geopackage.html ) de données géographiques par rapport à des formats textuels ou destinés à gérer d’importants volumes de données. 

La structure du S-57 n'est pas très complexe mais l'information relève d'un domaine spécialisé et l'accès des logiciels particuliers. (CPO-SIM)

La norme de cryptage S-63 protège les ENC diffusés par les centres agréés. Les modalités pratiques en sont : 
- Un cryptage par l'algorithme [Blowfish](https://en.wikipedia.org/wiki/Blowfish_(cipher), en hachant les données par la [fonction SHA-1](https://en.wikipedia.org/wiki/SHA-1) sur la base d'une clé aléatoire et en ajoutant une vérification CRC32. 
- L’utilisation de signatures au format DSA pour authentifier l'expéditeur des données. 
En pratique les signatures sont effectuées de manière centralisée par l'[IHO qui agit en tant qu'administrateur du système](https://en.wikipedia.org/wiki/S-63_(encryption_standard). (CPO-PRO)

Le S-57 est robuste : la norme impose une validation des données et suit les principes de l'ISO 8211 qui organise rigoureusement les données (CPO-ROB). 

La structure de données du S-57 peut être exprimée en ASCII ou sous forme binaire mais la spécification de produit des ENC exige que seule la forme binaire soit employée pour les cartes officielles. Il n’est donc pas possible d’avoir un accès direct à son contenu sous forme textuelle. De plus, une fois le contenu binaire décodé par des programmes adaptés (par exemple OGR), les libellés ne sont pas transparents et exigent un recourt aux spécifications ou l’application de la norme d’affichage par un autre programme pour accéder à l’information avec des connaissances hydrographiques générales (CPO-TRA). 
  
L’utilisation comme carte interactive, à laquelle est destinée le format, implique de restituer la donnée selon la norme d’affichage pour une consultation interactive. Au plan logiciel elle requiert :  

- Un système de navigation ECDIS pour lesquels les ENC sont primairement produits. Il existe des simulateurs d’ECDIS permettant de reproduire cette consultation sur un ordinateur de bureau. Il s’agit de logiciels propriétaires désormais essentiellement accessibles en ligne pour la formation des marins. 

- Un logiciel proposant la carte en simple consultation hors données de navigation. Il existe des logiciels libres permettant cette consultation. Des modules pour SIG peuvent également afficher les données conformément à la S-52. 

Une utilisation dérivée du format est la récupération des informations de référence que contient l’ENC sous forme de jeux de données géographiques. Dans ce cas les logiciels SIG génériques sont nécessaires. (CPO-AUT)

## Métadonnées internes
Les trois premiers blocs d’un ENC standard comportent des métadonnées internes concernant l’ensemble de la carte. 

Le bloc de métadonnées interne se nomme : Data Set Identification field – DSID. Il comporte des dates, des informations sur les producteurs et des  identifiants. 

Il comporte deux sous-blocs (l’interrogation de DSID les fournit aussi) : 

Data Set Structure Information field – DSSI : nombre d’enregistrements de divers types de la cellule.

Data Set Parameter field – DSPM : référentiels géographiques, unités de mesure. 

Les tableaux p. 23-25 de la spécification de produit les récapitulent ainsi que leurs valeurs. 

## Outils connus par la BnF

• Caractérisation : 

[OGR](https://trac.osgeo.org/osgeo4w/ ) avec la commande [OGR info](https://gdal.org/en/latest/programs/ogrinfo.html). L’interprétation des résultats nécessite toutefois le recours aux spécifications de produit car les libellés ne sont pas transparents. OGR permet d’afficher le détail des valeurs de chaque couche d’une livraison. 

Pour le DSID le seul résumé (-so) n’est pas suffisant. Il est nécessaire de demander le détail de la couche (commande : >ogrinfo « Chemin fichier.001 » DSID). 

Exemple de début d’extraction du DSID et interprétation :

| Valeurs extraites avec OGRinfo	|Interprétation avec les spec de produit (table page 23)|
| :------------| :------------- |
|DSID_EXPP (Integer) = 1	|Exchange Purpose. La valeur 1 indique que le jeu de données est nouveau.|
|DSID_INTU (Integer) = 5	|Intended Usage. La valeur 5 fait référence à un usage de navigation spécifique déterminé par une autre annexe.|
|DSID_DSNM (String) = FR502231.000	|Data Set Name. Le nom du jeu de données est FR502231.000|
|DSID_EDTN (String) = 0	|Edition Number. La valeur 0 signifie qu'il s'agit de la première édition du fichier.|

• Validation : GDAL avec la commande gdal_translate permet de tester la validité d'un fichier mais ne rapporte que la première erreur trouvée. 

• Édition : l'édition et la production de fichiers ASCII Grid est faite à partir de [systèmes d'information géographique](https://fr.wikipedia.org/wiki/Liste_des_logiciels_SIG). La bibliothèque open source [GDAL](https://gdal.org/) gère également l'ensemble des formats matriciels ou vectoriels géographiques, dont ASCII Grid. Cependant, un éditeur de texte peut aussi en permettre l'édition. 

## Usage ou présence dans les collections de la BnF
La BnF reçoit par dépôt légal le modèle numérique de terrain de l'IGN au format ASCII Grid (éditions à partir de 2018). 