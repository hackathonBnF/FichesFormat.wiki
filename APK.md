# Android Package (APK) ![Statut](https://img.shields.io/badge/-en_cours-yellow)

_Note : les termes en **gras** sont ceux des critères de préservation mentionnés dans le document général de recommandations._

## Description
Le format APK est un format conteneur permettant d'embarquer dans un fichier unique, fondé sur ZIP, les ressources nécessaires à l'installation d'une application sur un système Android. Il s'agit d'un format de diffusion à un utilisateur final, contrairement à sa variante APK universel et au format lié Android App Bundle.

Le format APK est maintenu par l'Android Open Source Project, mais l'influence sur ce format de Google via sa plateforme de distribution Google Play est de fait prépondérante. Il ne semble pas y avoir de brevets portant sur les composantes du format.

_Une présentation succincte 
* De son histoire et de son contexte de création (permettant notamment à l'institution de déterminer l'adéquation du format entre ses besoins et l'**expresssivité (CPS-EXP)** du format.

Du fait de sa structure standardisée, de son adoption très large, d'une documentation satisfaisante et de l'utilisation majoritaire de formats ouverts, ce format semble acceptable à la BnF dans une perspective de préservation à long terme. La Bibliothèque du Congrès le considère comme [un de ses formats préférés pour les logiciels](https://www.loc.gov/preservation/resources/rfs/software-videogames.html).

## Sociabilité
Le format APK est géré par le système d'exploitation Android, lui-même utilisé par la quasi-totalité des smartphones actuels, mis à part les iPhones.

Un fichier APK peut être téléchargé depuis des sites miroirs distribuant des fichiers APK ou depuis des entrepôts alternatifs à Google Play tels que F-Droid. La plupart des équipements fonctionnant sous Android peuvent alors les installer à condition d'autoriser manuellement l'installation d'applications depuis des sources inconnues.

En juin 2021, Microsoft annonce que Windows 11 disposera de _Windows Subsystem for Android (WSA)_, permettant de faire fonctionner des applications Android sur un ordinateur de bureau équipé de Windows.
## Relations à d’autres formats
Les fichiers APK sont une restriction du format conteneur Java Archive (JAR), lui-même une restriction du format conteneur [ZIP](ZIP).

Les plateformes de distribution limitant souvent la taille des applications à télécharger à quelques centaines de mégaoctets, on trouve des fichiers APK distribués avec des données supplémentaires dépendantes au format OBB (_Opaque Binary Blob_), parfois diffusés par des plateformes tierces sous forme de paquet XAPK (_Extended APK_) (**CPO-AUT**). Les fichiers XAPK sont des fichiers conteneurs ZIP embarquant un fichier APK et ses données OBB liées.

Depuis 2021, les applications Android ne sont plus distribuées sur le magasin d'applications Google Play Store sous forme de fichiers APK mais sous forme de fichiers Android App Bundle (extension .aab). Ces paquets comprennent plusieurs APK adaptés chacun à un type d'appareil Android. Le format AAB est un format de projet finalisé, comportant toutes les ressources nécessaires à la distribution sur une plateforme telle que Google Play, mais ne peut être installé sur un système Android.

Il est également possible de produire des paquets d'APK dont chaque fichier contenu est adapté à un type d'équipement spécifique. Ces fichiers sont produits par l'outil [bundletool](https://developer.android.com/tools/bundletool?hl=fr) et sont reconnaissables à leur extension `.apks`.

[Selon le site FileInfo](https://fileinfo.com/extension/apkm), le site APK Mirror, qui distribuait également les applications APK, ne pouvant pas faire de même avec les fichiers .aab, a créé son propre format de paquet d'application, chiffré, utilisable seulement avec son installeur. Ces paquets "Android App Bundle Mirror" portent l'extension .apkm.

## Versions

Les applications sont _[ont été ?]_ livrées aux plateformes de distribution sous forme d'APK dits « universels » : ces derniers embarquent dans le même conteneur des contenus adaptés à toutes les tailles d'écran. Ils ont de ce fait un poids conséquent. Les plateformes de distribution se chargent ensuite de délivrer à l'utilisateur final un APK spécifiquement adapté à son équipement.

Le format n'a pas de version à proprement parler ; il est cependant dépendant des évolutions du système d'exploitation Android qui a connu [de très nombreuses versions majeures](https://fr.wikipedia.org/wiki/Historique_des_versions_d%27Android#Versions_officielles) depuis son introduction en 2008. Il s'agit donc d'un format en évolution rapide (**stabilité** (CPO-STA)). Des problèmes de rétrocompatibilité sont donc à anticiper.
## Contenu
Les fichiers APK contiennent notamment les fichiers suivants :
* `META-INF/MANIFEST.MF` : liste des fichiers contenus dans le paquet et empreinte numérique ;
* `AndroidManifest.xml` : métadonnées du paquet dans un format XML binaire.

_**Dans le cas d’un format de flux (ou « codec »)**, on précisera dans quels conteneurs il peut être embarqué, et s’il existe un rapport particulier avec l’un d’eux._
## Organisme de maintenance et documentation de référence
Le format APK est maintenu par l'[Android Open Source Project](https://source.android.com/?hl=fr), mais l'influence de son utilisateur principal, Google, est prépondérante. De fait, les spécifications complètes du format ne sont pas publiées.

Néanmoins, le site officiel d'Android, dans ses Guides du développeur, fournit des informations conséquentes sur la structure du format :
* Concepts de base des applications, Android, mis à jour le 2 avril 2024, [URL actuelle](https://developer.android.com/guide/components/fundamentals), [version archivée](https://web.archive.org/web/20240611105008/https://developer.android.com/guide/components/fundamentals).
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
On décrira ici les caractéristiques techniques ayant un impact sur la durabilité des données, en particulier sur les critères de **compacité** (CPO-COM, notamment le ou les algorithme(s) de compression disponibles), **simplicité** (CPO-SIM), **mécanismes de protection** (CPO-PRO), **robustesse** (CPO-ROB), **transparence** (CPO-TRA) et .

Du fait de sa nature de conteneur fondé sur ZIP et de formats ouverts tels qu'XML, le format APK est relativement **transparent (CPO-TRA)** : tous les outils manipulant le format ZIP ou le format JAR sont utilisables.

L'**indépendance / autonomie** (CPO-AUT) du format est également satisfaisante : l'ensemble des ressources nécessaires à l'installation et au fonctionnement de l'application est empaqueté dans un unique fichier conteneur. Les dépendances envers des composants matériels et logiciels sont en outre déclarés dans le manifeste.
## Métadonnées internes

Des métadonnées internes sont portées par le fichier `AndroidManifest.xml` situé à la racine du conteneur. Il s'agit notamment de :
* `//uses-sdk/@android:targetSdkVersion` : version cible d'Android pour l'application ;
* `//uses-sdk/@android:minSdkVersion` : version minimale d'Android pour l'application ;
* Attributs de l'élément `//supports-screens` (`@anyDensity`, `@smallScreens`, `@normalScreens`, `@largeScreens`, `@xlargeScreens`) : taille(s) d'écran pour laquelle (lesquelles) l'application est prévue (cet élément figure dans les APK universels mais non dans les APK délivrés à l'utilisateur final) ;
* `//uses-library/@android:name` : bibliothèques partagées nécessaires à l'application ;
* `//uses-feature/@android:name` : autres dépendances matérielles ou logicielles.

On notera que lorsqu'il s'agit d'un APK universel (voir la section [Relations à d'autres formats](#relations-à-dautres-formats) plus haut), tous les attributs de l'élément `supports-screens` cités plus haut ont pour valeur `True` (toutes les tailles d'écran sont donc supportées).

Les deux derniers éléments portent un attribut `android:required` valant `True` ou `False`, permettant ainsi d'identifier si le composant est optionnel ou obligatoire.

Pour plus d'informations sur les informations figurant dans le manifeste, on se reportera à [la présentation du manifeste de l'application](https://developer.android.com/guide/topics/manifest/manifest-intro?hl=fr) dans le guide du développeur.

On notera que le fichier `AndroidManifest.xml` est souvent de l'XML sous forme binaire ; pour extraire le fichier et le décoder, il est possible d'utiliser l'outil Androguard avec la ligne de commande suivante :

`androguard axml monFichier.apk -o manifesteDecode.xml`

## Outils connus par la BnF
La production d'un fichier APK repose sur la compilation par [les outils Android SDK](https://developer.android.com/studio?hl=fr) du code (généralement en [Kotlin](https://fr.wikipedia.org/wiki/Kotlin_(langage)) ou en [C++](https://fr.wikipedia.org/wiki/C%2B%2B)) et des ressources additionnelles de l'application. [Une liste d'outils en ligne de commande embarqués dans Android SDK](https://developer.android.com/tools?hl=fr) est disponible dans le guide du développeur.

Plusieurs outils sont disponibles pour manipuler les fichiers APK ; on citera parmi d'autres le logiciel [Androguard](https://androguard.readthedocs.io/en/latest/).

_On citera dans cette section les outils que la BnF considère comme particulièrement utiles pour réaliser :
- la caractérisation ;
- la validation du format ;
- et, le cas échéant, la production ou la migration.

On mentionnera  si l'une des versions de l'outil est préférable à une autre._
## Usage ou présence dans les collections de la BnF
La BnF a déjà collecté un certain nombre d'applications au format APK et envisage le dépôt légal des applications pour mobile sous la variante du format nommée plus haut « APK universel ».