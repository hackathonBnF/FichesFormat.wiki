# Traitement de texte Office Open XML (DOCX) ![Statut](https://img.shields.io/badge/-en_cours-yellow)

_Note : les termes en **gras** sont ceux des critères de préservation mentionnés dans le document général de recommandations._

Une source non officielle mais pas inintéressante : https://linuxfr.org/news/une-histoire-de-formats-il-n-y-a-pas-que-la-taille-qui-compte#fnref5

## Description
Une présentation succincte 
* De l'**expressivité (CPS-EXP)** du format, c'est-à-dire de son usage et de ses fonctionnalités ;
* De sa position dans le cycle de production des contenus (capture, _authoring_, export/finalisation, distribution/diffusion finale) ;
* De son histoire et de son contexte de création (permettant notamment à l'institution de déterminer l'adéquation du format entre ses besoins et l'expressivité du format ;
* Ainsi que de son statut : ouvert, c'est-à-dire **documenté** (CPO-DOC) et **libre d'utilisation** (CPO-LIB), ou propriétaire.

On y détaille également d'éventuels intitulés alternatifs sous lesquels est connu le format.

Enfin, on résume en quelques phrases l'adaptation du format à la préservation à long terme (ex. [pour le format MP3](MP3)).
## Qualité et caractéristiques du flux
**Dans le cas d'un format de flux ou « codec »**, on mentionne ici les caractéristiques minimales et maximales de qualité permises par le format (profondeur et fréquence d'échantillonnage, nombre de canaux, etc.).
## Sociabilité
Une évaluation du niveau d’adoption du format (CPO-SOC), de sa(ses) **communauté(s) d'utilisateurs** et du niveau de support logiciel et matériel (CPO-OUT).
## Relations à d’autres formats

Le format est une spécialisation du format [ZIP](ZIP). Tous les outils permettant d'exploiter des fichiers ZIP fonctionnent donc sur DOCX - il est possible de vérifier l'intégrité des composants du DOCX avec la commande `zip -T`, d'afficher la structure interne du fichier avec la commande `unzip -l`, etc.

Le format remplace, à partir de la version du pack Office 2007, le format binaire non documenté DOC.

## Versions
La section détaille les différentes versions successives ayant un impact significatif sur la durabilité des données. On évoquera ici le niveau de **stabilité** (CPO-STA) du format. Si le format définit des profils spécifiques (par exemple, « High profile » pour H.264), en particulier s'ils permettent de déduire l'usage prévu du contenu par le créateur, on les mentionnera ici.
## Contenu
_On détaille ici la nature des **contenus additionnels embarqués** (CPO-ADD) et leurs usages. La section en lien [Métadonnées internes](#Métadonnées) fournit plus de détails sur ce type de contenu précis. On précise les formats ou « codecs » embarqués des différents flux de données.

S'il est pertinent de détailler la structure interne du format (en-tête, « blocs » ou sections, élément final, etc.), il est recommandé de l'aborder dans cette section._

L'anatomie d'un fichier DOCX est décrite à [cette page](http://officeopenxml.com/anatomyofOOXML.php).

Il est possible d'inclure dans un fichier DOCX des contenus de nature diverse : images ([JPEG](JFIF), [TIFF](TIFF), PNG, SVG, etc.), documents [PDF](PDF), fichiers bureautiques du pack Microsoft Office éditables directement depuis le fichier DOCX (PPTX, XLSX, etc.), vidéos, et de manière générale tout fichier quel que soit son format. Ces fichiers sont accessibles en ouvrant le fichier DOCX avec un gestionnaire de fichiers conteneurs, dans le répertoire `word/media`. Néanmoins, leur nom de fichier originel n'est pas préservé.

## Organisme de maintenance et documentation de référence
Cette section donne l'identifiant du standard / de la norme décrivant le format ou à défaut son site officiel, ainsi que, le cas échéant, de la documentation additionnelle ou des études exhaustives sur le format dans une perspective de préservation à long terme.

Chaque ressource web doit avoir été collectée par Internet Archive ; la référence doit mentionner à la fois la ressource dans cet entrepôt et l'URL actuelle de la ressource. Ex. : 
* Spécification du DSF : _DSF File Format Specification_, Sony, v. 1.01 [URL actuelle](https://dsd-guide.com/sites/default/files/white-papers/DSFFileFormatSpec_E.pdf), [version archivée](https://web.archive.org/web/20220623042026/https://dsd-guide.com/sites/default/files/white-papers/DSFFileFormatSpec_E.pdf).

Dans le cas où l'URL n'a pas été collectée par IA, on se rend sur [le site](https://web.archive.org/) et on demande la collecte en entrant l'URL dans la fenêtre de texte en bas à droite, intitulée « Save page now ».
## Identifiants
On indiquera dans cette section le(s) identifiant(s) correspondant au format dans les registres de formats [_Sustainability of Digital Formats_](https://www.loc.gov/preservation/digital/formats/)  de la Bibliothèque du Congrès, [Wikidata](https://www.wikidata.org/), [PRONOM](http://www.nationalarchives.gov.uk/PRONOM/) de _The National Archives_ et le wiki [_Just Solve the File Format Problem_](http://fileformats.archiveteam.org).

Extensions : `.docx`, `.docm` (permettant d'embarquer des macros), `.dotx` (fichier destiné à embarquer des styles).

Type(s) MIME : `application/vnd.openxmlformats-officedocument.wordprocessingml.document`

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q](https://www.wikidata.org/wiki/Q)    |
|   Bibliothèque du Congrès  |    [fdd](https://www.loc.gov/preservation/digital/formats/fdd/fdd.shtml)   |
| PRONOM        |   [fmt/](https://www.nationalarchives.gov.uk/PRONOM/fmt/)     |
| Just Solve the File Format Problem      |   [XXX](http://fileformats.archiveteam.org/wiki/)     |
## Caractéristiques techniques
On décrira ici les caractéristiques techniques ayant un impact sur la durabilité des données, en particulier sur les critères de **compacité** (CPO-COM, notamment le ou les algorithme(s) de compression disponibles), **simplicité** (CPO-SIM), **mécanismes de protection** (CPO-PRO), **robustesse** (CPO-ROB), **transparence** (CPO-TRA) et **indépendance / autonomie** (CPO-AUT).
## Métadonnées internes
_Lorsque le format peut embarquer des métadonnées internes, qu'elles soient descriptives, de provenance ou techniques, on signale dans cette section le type d’information et le formalisme de ces métadonnées._

Les fichiers DOCX conservent, comme leur ancêtre DOC, des métadonnées telles que le temps d'édition et le nombre d'enregistrements successifs.
## Outils connus par la BnF
_On cite dans cette section les outils que la BnF considère comme particulièrement utiles pour réaliser :
- la caractérisation ;
- la validation du format ;
- et, le cas échéant, la production ou la migration.

On précise si l'une des versions de l'outil est préférable à une autre._

* Exploration : les gestionnaires d'archives tels que 7-Zip peuvent ouvrir les fichiers DOCX comme des fichiers ZIP et accéder à leur contenu.
* L'outil [Apache Tika](https://tika.apache.org/) est capable d'extraire les propriétés des fichiers DOCX avec l'option `-m`, le texte avec l'option `-t` et les fichiers inclus (images, mais aussi tout fichier encapsulé) avec l'option `-z` (Tika fournit à cette occasion le type MIME des éléments extraits).

## Usage ou présence dans les collections de la BnF
Cette section décrit le ou les usage(s) majoritaire(s) du format à la BnF, et signale dans quels cas des fichiers de ce format ont intégré les collections de l'établissement.