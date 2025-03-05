# GeoJP2 ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description
GeoJP2 ou GeoTIFF in JPEG2000 est un format cartographique ouvert de métadonnées géographiques embarquées dans un fichier JPEG2000.  Il a d'abord été développé comme format fermé par Mapping Science en 2003. Mapping Science a été racheté par LizardTech qui a publié une version ouverte du format en 2004 (CPO-DOC). [LizardTech a ensuite fusionné avec Extensis en 2018](https://www.linkedin.com/company/lizardtech). GeoJP2 en est la propriété et une marque déposée. (CPO-LIB) 

Le format utilise les tags du [GeoTIFF](https://github.com/hackathonBnF/FichesFormat/wiki/GeoTIFF) pour établir un géoréférencement interne à l'image JP2. Il hérite de l'efficacité du GeoTIFF pour le géoréférencment simple (tous les systèmes de référence du répertoire EPSG) mais n'est comme lui pas adapté pour représenter des relations spatiales complexes comme les cubes 3D, les mosaïques d'images ou les séries temporelles. L’intégration additionnelle d’un World File d’Esri est optionnelle.(CPO-EXP)

GeoJP2 ne doit pas être confondu avec [GMLJP2 (ou « GML in JPEG2000 »)](https://www.ogc.org/fr/publications/standard/gmljp2/), le mécanisme de géoréférencement interne concurrent pour JPEG2000, standardisé par l’Open Geospatial Consortium . Par parallélisme, [GeoJP2 est parfois désigné sous l’appellation explicite de « GeoTIFF in JPEG2000 »](https://docs.safe.com/fme/html/FME-Form-Documentation/FME-ReadersWriters/jpeg2000/jpeg2000.htm). Les rédacteurs de la spécification de 2004 (LizardTech) proposent une alternative proche en titre (« The "GeoTIFF Box" Specification for JPEG 2000 Metadata ») pour éviter d'utiliser GeoJP2, qui est une marque déposée, et faciliter la diffusion du format.  

Enfin, GeoJP2 est aussi parfois nommé [GeoJPEG2000](http://giswiki.org/wiki/GeoJPEG2000) par développement du sigle. Cependant, le seul nom officiel du format est GeoJP2 et l’usage de GeoJPEG2000 présente le risque d’évoquer tout fichier JPEG2000 géoréférencé, quelle que soit la méthode [(par exemple un World file dans le sondage OPF sur les formats de préservation)](https://docs.google.com/spreadsheets/d/1XjEjFBCGF3N1spNZc1y0DG8_Uyw18uG2j8V2bsQdYjk/edit?gid=1902803010#gid=1902803010).  

Pour la préservation, GeoJP2 présente le handicap d'être un standard de fait concurrencé par un standard OGC visant la même fonction (GMLJP2). Son avantage est d'être simple, de reposer sur des formats dont les standards sont eux stables et d'être potentiellement plus compact que des formats non basés sur JPEG2000 comme GeoTIFF. 

## Sociabilité
JPEG2000 est couramment proposé au côté de TIFF pour la diffusion des images de télédétection, par exemple par [Ordnance survey](https://www.ordnancesurvey.co.uk/products/os-mastermap-imagery-layer#technical), [Airbus intelligence](https://www.intelligence-airbusds.com/en/8723-pleiades-and-spot-6-7-format-delivery) ou [TerraMetrics](https://terrametrics.com/v2/truearth-imagery/) alors que TIFF domine pour les cartes statiques. Le géoréférencement GeoJP2 se rencontre par conséquent sur ce premier segment documentaire. 

L’IGN français utilise GeoJP2 pour diffuser ses orthophotgraphies. GeoJP2 est également un des formats recommandés en 2023 par le [rapport du groupe de travail des Nations Unies pour la diffusion des orthoimages](https://un-ggim-europe.org/wp-content/uploads/2023/03/UN-GGIM-Europe_WGA_Recommandation_Content_theme-OI-v1.1.pdf). GeoJP2 est le format d’archivage de l’imagerie à l’IGN. Il est un des deux formats de [diffusion des cartes statiques à l'IGN](https://geoservices.ign.fr/sites/default/files/2022-01/DL_raster_SCAN.pdf). (CPO-SOC)

Enfin le GeoJP2 est pris en charge par les systèmes d’information géographique dominant le marché, QGIS et ARCGIS. [La bibliothèque GDAL permet de le lire](https://gdal.org/en/stable/drivers/raster/jp2openjpeg.html). (CPO-OUT)

## Relations à d’autres formats

Le format est une spécialisation du format JPEG2000 s’appuyant sur le format GeoTIFF 1.0 et le format World File d’ESRI. 

Pour le géoréférencement interne du JPEG2000, le format a pour concurrent GMLJP2, qui utilise le GML et non la GeoTIFF à cette fin.   

## Versions

La version 0.0 (appel à commentaires) des spécifications de LizardTech de 2004, la seule disponible pour les producteurs, est de fait en vigueur .  

## Contenu 

GeoJP2 consiste à inclure obligatoirement un fichier GeoTIFF dégénéré dans une boîte de type "UUID" autorisé par le format JP2. Comme GeoTIFF il utilise uniquement six tags TIFF pour enregistrer l'information géographique : [33550, 34264, 33922, 34735, 34736, et 34737](https://www.loc.gov/preservation/digital/formats/content/tiff_tags.shtml).

Un World File Esri peut théoriquement être placé dans une autre boîte mais son expressivité est inférieure au GeoTIFF, rendant son usage peu attractif.

## Organisme de maintenance et documentation de référence

GeoJP2 ne dispose plus de site officiel depuis que LizardTech a été intégré dans Extensis, société qui ne propose aucune ressource sur le format. [La spécification 0.0 qui sert de référence aux producteurs est archivée sur Internet Archive](https://web.archive.org/web/20130112181319/http:/www.lizardtech.com/download/geo/geotiff_box.txt) 

[Les spécifications ne sont plus maintenues par un organisme actif]( https://github.com/opengeospatial/geotiff/issues/97) mais celles du GeoTIFF relèvent d’un standard de l’OGC et celles du JPEG2000 de l'ISO. [Le World file d’Esri est lui un format très simple et ouvert.](https://fr.wikipedia.org/wiki/World_file)  Par ailleurs, un producteur de référence, [l'IGN documente son usage du format.](https://geoservices.ign.fr/sites/default/files/2023-11/DT_JPEG2000.pdf )(CPO-STA) (CPO-DOC)

## Identifiants

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q28757848](https://www.wikidata.org/wiki/Q28757848)    |
|   Bibliothèque du Congrès  |    [-](https://www.loc.gov/preservation/digital/formats/fdd/fdd.shtml)   |
| PRONOM        |   [-](https://www.nationalarchives.gov.uk/PRONOM/fmt/)     |
| Just Solve the File Format Problem      |   [GeoJP2](http://fileformats.archiveteam.org/wiki/GeoJP2)     |

## Caractéristiques techniques
Le format est simple à mettre en œuvre en utilisant la structure du GeoTIFF qui est un des formats d'images géoréférencées les plus répandus (CPO-SIM). Il bénéficie des capacités de compression de JPEG2000 et de sa robustesse (voir cette fiche) (CPO-COM) et (CPO-ROB).   

## Métadonnées internes
Les métadonnées géographiques fournies par le GeoTIFF sont très expressives pour un géoréférencement simple. Cependant le format n'est pas adapté pour décrire des relations spatiales plus complexes (mosaïques, 3D au delà de l'altitude). 

## Outils connus par la BnF

* **Caractérisation** : GDAL avec la commande « gdalinfo » donne un rapport détaillé sur les métadonnées de géoréférencement.  
* **Validation** : une conversion dans GDAL du fichier peut indiquer des erreurs dans sa formation. FME est une solution payante de validation des formats géographiques. 
* **Édition** : l'édition et la production de fichiers GeoJP2 est faite à partir de [systèmes d'information géographique](https://fr.wikipedia.org/wiki/Liste_des_logiciels_SIG). La bibliothèque open source [GDAL](https://gdal.org/) gère également l'ensemble des formats matriciels ou vectoriels géographiques, dont GeoJP2.

## Usage ou présence dans les collections de la BnF

La BnF reçoit par dépôt légal la collection d’orthophotographies RVB et infrarouge couleur de l’Institut national de l’Information géographique et forestière (IGN) au format GeoJP2 avec un taux de compression nominal 20 (éditions postérieures à 2015).