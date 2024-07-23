# Android Package (APK) ![Statut](https://img.shields.io/badge/-en_cours-yellow)

_Note : les termes en **gras** sont ceux des critères de préservation mentionnés dans le document général de recommandations._

## Description
Une présentation succincte 
* De l’usage et des capacités du format ;
* De son histoire et de son contexte de création (permettant notamment à l'institution de déterminer l'adéquation du format entre ses besoins et l'**expresssivité (CPS-EXP)** du format ;
* Ainsi que de son statut : ouvert, c'est-à-dire **documenté** (CPO-DOC) et **libre d'utilisation** (CPO-LIB), ou propriétaire.

On y détaille également d'éventuels intitulés alternatifs sous lesquels est connu le format.

Enfin, on résume en quelques phrases l'adaptation du format à la préservation à long terme (ex. [pour le format MP3](MP3)).
## Qualité et caractéristiques du flux
**Dans le cas d'un format de flux ou « codec »**, mentionner ici les caractéristiques minimales et maximales de qualité permises par le format (profondeur et fréquence d'échantillonnage, nombre de canaux, etc.).
## Sociabilité
Une évaluation du niveau d’adoption du format (CPO-SOC), de sa(ses) **communauté(s) d'utilisateurs** et du niveau de support logiciel et matériel (CPO-OUT).
## Relations à d’autres formats
Les fichiers APK sont une restriction du format conteneur Java Archive (JAR), lui-même une restriction du format conteneur [ZIP](ZIP).

Les applications sont _[ont été ?]_ livrées aux plateformes de distribution sous forme d'APK dits « universels » : cest derniers embarquent dans le même conteneur des contenus adaptés à toutes les tailles d'écran. Ils ont de ce fait un poids conséquent. Les plateformes de distribution se chargent ensuite de délivrer à l'utilisateur final un APK spécifiquement adapté à son équipement.

Les plateformes de distribution limitant souvent la taille des applications à télécharger à quelques centaines de mégaoctets, on trouve des fichiers APK distribués avec des données supplémentaires dépendantes au format OBB (_Opaque Binary Blob_), parfois diffusés par des plateformes tierces sous forme de paquet XAPK (_Extended APK_) (**CPO-AUT**). Les fichiers XAPK sont des fichiers conteneurs ZIP embarquant un fichier APK et ses données OBB liées.

Depuis 2021, les applications Android ne sont plus distribuées sur le magasin d'applications Google Play Store sous forme de fichiers APK mais sous forme de fichiers Android App Bundle (extension .aab). Ces paquets comprennent plusieurs APK adaptés chacun à un type d'appareil Android. [Selon le site FileInfo](https://fileinfo.com/extension/apkm), le site APK Mirror, qui distribuait également les applications APK, ne pouvant pas faire de même avec les fichiers .aab, a créé son propre format de paquet d'application, chiffré, utilisable seulement avec son installeur. Ces paquets "Android App Bundle Mirror" portent l'extension .apkm.

## Versions
S’il a différentes versions successives ayant un impact significatif sur la durabilité des données. On évoquera ici le niveau de **stabilité** (CPO-STA) du format. Si le format définit des profils spécifiques (par exemple, "High profile" pour H.264), en particulier s'ils permettent de déduire l'usage prévu du contenu par le créateur, on les détaillera ici.
## Contenu
Les fichiers APK contiennent notamment les fichiers suivants :
* `META-INF/MANIFEST.MF` : liste des fichiers contenus dans le paquet et empreinte numérique ;
* `AndroidManifest.xml` : métadonnées du paquet dans un format XML binaire.

_**Dans le cas d’un format de flux (ou « codec »)**, on précisera dans quels conteneurs il peut être embarqué, et s’il existe un rapport particulier avec l’un d’eux._
## Organisme de maintenance et documentation de référence
Cette section donne l'identifiant du standard / de la norme décrivant le format ou à défaut son site officiel, ainsi que, le cas échéant, de la documentation additionnelle ou des études exhaustives sur le format dans une perspective de préservation à long terme.

Chaque ressource web doit avoir été collectée par Internet Archive ; la référence doit mentionner à la fois la ressource dans cet entrepôt et l'URL actuelle de la ressource. Ex. : 
* Spécification du DSF : _DSF File Format Specification_, Sony, v. 1.01 [URL actuelle](https://dsd-guide.com/sites/default/files/white-papers/DSFFileFormatSpec_E.pdf), [version archivée](https://web.archive.org/web/20220623042026/https://dsd-guide.com/sites/default/files/white-papers/DSFFileFormatSpec_E.pdf).

Dans le cas où l'URL n'a pas été collectée par IA, se rendre sur [le site](https://web.archive.org/) et demander la collecte en entrant l'URL dans la fenêtre de texte en bas à droite, intitulée "Save page now".
## Identifiants
On indiquera dans cette section le(s) identifiant(s) correspondant au format dans les registres de formats [_Sustainability of Digital Formats_](https://www.loc.gov/preservation/digital/formats/)  de la Bibliothèque du Congrès, [Wikidata](https://www.wikidata.org/), [PRONOM](http://www.nationalarchives.gov.uk/PRONOM/) de _The National Archives_ et le wiki [_Just Solve the File Format Problem_](http://fileformats.archiveteam.org).

Extension : apk.

Type(s) MIME non officiel : `application/vnd.android.package-archive`.

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q596391](https://www.wikidata.org/wiki/Q596391)    |
|   Bibliothèque du Congrès  |    [fdd000592](https://www.loc.gov/preservation/digital/formats/fdd/fdd000592.shtml)   |
| Just Solve the File Format Problem      |   [APK](http://fileformats.archiveteam.org/wiki/APK)     |
## Caractéristiques techniques
On décrira ici les caractéristiques techniques ayant un impact sur la durabilité des données, en particulier sur les critères de **compacité** (CPO-COM, notamment le ou les algorithme(s) de compression disponibles), **simplicité** (CPO-SIM), **mécanismes de protection** (CPO-PRO), **robustesse** (CPO-ROB), **transparence** (CPO-TRA) et **indépendance / autonomie** (CPO-AUT).
## Métadonnées internes

Des métadonnées internes sont portées par le fichier `AndroidManifest.xml` situé à la racine du conteneur. Il s'agit notamment de :
* `//uses-sdk/@android:targetSdkVersion` : version cible d'Android pour l'application ;
* `//uses-sdk/@android:minSdkVersion` : version minimale d'Android pour l'application ;
* Attributs de l'élément `//supports-screens` (`@anyDensity`, `@smallScreens`, `@normalScreens`, `@largeScreens`, `@xlargeScreens`) : taille(s) d'écran pour laquelle (lesquelles) l'application est prévue (cet élément figure dans les APK universels mais non dans les APK délivrés à l'utilisateur final) ;
* `//uses-library/@android:name` : bibliothèques partagées nécessaires à l'application ;
* `//uses-feature/@android:name` : autres dépendances matérielles ou logicielles.

On notera que lorsqu'il s'agit d'un APK universel (voir la section [Relations à d'autres formats](#relations-à-dautres-formats) plus haut), tous les attributs de l'élément `supports-screens` cités plus haut ont pour valeur `True` (toutes les tailles d'écran sont donc supportées).

On notera que le fichier `AndroidManifest.xml` est souvent de l'XML sous forme binaire ; pour extraire le fichier et le décoder, il est possible d'utiliser l'outil Androguard avec la ligne de commande suivante :

`androguard axml monFichier.apk -o manifesteDecode.xml`

## Outils connus par la BnF

Plusieurs outils sont disponibles pour manipuler les fichiers APK ; on citera parmi d'autres le logiciel [Androguard](https://androguard.readthedocs.io/en/latest/).

_On citera dans cette section les outils que la BnF considère comme particulièrement utiles pour réaliser :
- la caractérisation ;
- la validation du format ;
- et, le cas échéant, la production ou la migration.

On mentionnera  si l'une des versions de l'outil est préférable à une autre._
## Usage ou présence dans les collections de la BnF
Cette section décrit le ou les usage(s) majoritaire(s) du format à la BnF, et signale dans quels cas des fichiers de ce format ont intégré les collections de l'établissement.