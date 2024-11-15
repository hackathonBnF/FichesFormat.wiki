# Universal Disk Format (UDF) ![Statut](https://img.shields.io/badge/-en_cours-yellow)

_Note : les termes en **gras** sont ceux des critères de préservation mentionnés dans le document général de recommandations._

## Description

UDF (Universal Disk Format) est un système de fichiers ouvert (CPO-LIB) normalisé par l'International Organization for Standardization (ISO) et l'European Computer Manufacturers Association (ECMA). Il a été développé par [l'Optical Storage Technology Association](https://en.wikipedia.org/wiki/Optical_Storage_Technology_Association) (OSTA). Il a été normalisé (CPO-DOC) en 1995 par l'ISO ([ISO-13346-1](https://www.iso.org/fr/standard/26783.html)) et en 1992 par l'ECMA ([ECMA-167](https://ecma-international.org/publications-and-standards/standards/ecma-167/)) pour sa première édition. UDF est a proprement parler un profil de ces spécifications, défini en 1995.

UDF a d'abord été conçu par l'OSTA pour remplacer les systèmes de fichiers ISO-9660 sur les supports optiques. Puis le [consortium DVD](https://en.wikipedia.org/wiki/DVD_Forum) l'adopte comme système de fichiers pour les DVD Vidéos et Audio. Le système de fichiers est également adapté aux autres types de stockage (disquettes, mémoires flash, disques durs, etc.).

Enfin, on résume en quelques phrases l'adaptation du format à la préservation à long terme (ex. [pour le format MP3](MP3)).

## Sociabilité
UDF est notamment le système de fichiers officiel utilisé pour les DVD Vidéos et Audio.

UDF est un système de fichiers supporté par de nombreux systèmes d'exploitation : AIX, AmigaOS, BeOS/magnussoft/ZETA/Haiku, OS/2, FreeBSD, Linux kernel (2.6.0-2.6.25, 2.6.26 et suivant, Mac OS (8.1-8.5, 8.6, 9, X 10.0-10.3,10.5 et suivant), NetBSD, OpenBSD, Solaris, DOS, FreeDOS, [Windows](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-fscc/d4bc551b-7aaf-4b4f-ba0e-3a75e7c528f0?redirectedfrom=MSDN) (3.11, 95, 98, Me, 2000, XP, Server 2003, Vista, 7 et suivant).

[Tableau des systèmes d'exploitation compatibles UDF](https://en.wikipedia.org/wiki/Universal_Disk_Format) (Wikipédia)

(**Sources/Vérifier**)

Une évaluation du niveau d’adoption du format (CPO-SOC), de sa(ses) **communauté(s) d'utilisateurs** et du niveau de support logiciel et matériel (CPO-OUT).
## Relations à d’autres formats

UDF partage une partie de sa structure avec le système de fichiers ISO-9660 (volume descriptor). Dans sa version 1.5, il définit le format UDF Bridge qui permet d'incorporer un système de fichiers ISO-9660 qui partage ses données avec le système de fichiers UDF présent sur le même support. Concrètement cela permet d'utiliser le support à la fois en tant que système UDF et en tant que système ISO-9660 pour les systèmes qui ne le supportent pas.

**Préciser les profils d'UDF? En particulier vis-à-vis des DVD Vidéo.**

On précise ici
- si le format est une extension, une restriction ou s’inspire simplement d’un autre format ;
- si le format a des ancêtres et/ou des successeurs officiels.
## Versions

|  Révision   |    Date    |   Fonctionnalités majeures    |
| :------------| :----------- | :------------- |
| [1.00](http://www.osta.org/specs/pdf/udf100.pdf)   | 24-10-1995  |       |   
| [1.01](http://www.osta.org/specs/pdf/udf101.pdf)   | 03-11-1995  |       | 
| [1.02](http://www.osta.org/specs/pdf/udf102.pdf)   | 30-08-1996  |   Première version. Pour les médias en lecture seulement et les disques durs   |
| [1.50](http://www.osta.org/specs/pdf/udf150.pdf)   | 04-02-1997  |   Les médias inscriptibles une seule fois semblent être des médias modifiables. Gestion des blocs défectueux.   |
| [2.00](http://www.osta.org/specs/pdf/udf200.pdf)   | 03-04-1998  |   Ajout des flux nommés.   |
| [2.01](http://www.osta.org/specs/pdf/udf201.pdf)   | 15-03-2000  |   Corrections d'erreurs mineures.   |
| [2.50](http://www.osta.org/specs/pdf/udf250.pdf)   | 30-04-2003  |   Ajout de la partition de métadonnées pour améliorer les performances.   |
| [2.60](http://www.osta.org/specs/pdf/udf260.pdf)   | 01-03-2005  |   Ajout d'une partition de pseudo-surcharge.   |
| [Secure](http://www.osta.org/specs/pdf/SecureUDF_1_00.pdf)   | 02-2002  |      |


S’il a différentes versions successives ayant un impact significatif sur la durabilité des données. On évoquera ici le niveau de **stabilité** (CPO-STA) du format. Si le format définit des profils spécifiques (par exemple, "High profile" pour H.264), en particulier s'ils permettent de déduire l'usage prévu du contenu par le créateur, on les détaillera ici.
## Contenu (pour un format conteneur) / Conteneur (pour un format de flux ou « codec »)
**Pour un format conteneur**, on détaille ici la nature des **contenus additionnels embarqués** (CPO-ADD) et leurs usages. La section en lien [Métadonnées internes](#Métadonnées) fournit plus de détails sur ce type de contenu précis. On précise les formats ou « codecs » embarqués des différents flux de données.

**Dans le cas d’un format de flux (ou « codec »)**, on précisera dans quels conteneurs il peut être embarqué, et s’il existe un rapport particulier avec l’un d’eux.
## Organisme de maintenance et documentation de référence
Cette section donne l'identifiant du standard / de la norme décrivant le format ou à défaut son site officiel, ainsi que, le cas échéant, de la documentation additionnelle ou des études exhaustives sur le format dans une perspective de préservation à long terme.

Chaque ressource web doit avoir été collectée par Internet Archive ; la référence doit mentionner à la fois la ressource dans cet entrepôt et l'URL actuelle de la ressource. Ex. : 
* Spécification du DSF : _DSF File Format Specification_, Sony, v. 1.01 [URL actuelle](https://dsd-guide.com/sites/default/files/white-papers/DSFFileFormatSpec_E.pdf), [version archivée](https://web.archive.org/web/20220623042026/https://dsd-guide.com/sites/default/files/white-papers/DSFFileFormatSpec_E.pdf).

Dans le cas où l'URL n'a pas été collectée par IA, se rendre sur [le site](https://web.archive.org/) et demander la collecte en entrant l'URL dans la fenêtre de texte en bas à droite, intitulée "Save page now".
## Identifiants
On indiquera dans cette section le(s) identifiant(s) correspondant au format dans les registres de formats [_Sustainability of Digital Formats_](https://www.loc.gov/preservation/digital/formats/)  de la Bibliothèque du Congrès, [Wikidata](https://www.wikidata.org/), [PRONOM](http://www.nationalarchives.gov.uk/PRONOM/) de _The National Archives_ et le wiki [_Just Solve the File Format Problem_](http://fileformats.archiveteam.org).

Extension(s) : on indique ici la ou les extensions officielles ou fréquemment utilisées.

Type(s) MIME : si la fiche décrit un format de fichiers (et non un format de flux, audio ou vidéo en particulier), on indique ici le(s) types MIME, en signalant leur caractère officiel (inscrit à l'IANA) ou non.

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q853645](https://www.wikidata.org/wiki/Q853645)    |
|   Bibliothèque du Congrès  |    [fdd000348](https://www.loc.gov/preservation/digital/formats/fdd/fdd000348.shtml)   |
| PRONOM        |   [fmt/1738](https://www.nationalarchives.gov.uk/PRONOM/fmt/1738)     |
| Just Solve the File Format Problem      |   [Universal_Disk_Format](http://fileformats.archiveteam.org/wiki/Universal_Disk_Format)<br> [ISO_image](http://fileformats.archiveteam.org/wiki/ISO_image)<br> [ISO_9660](http://fileformats.archiveteam.org/wiki/ISO_9660)     |
## Caractéristiques techniques
On décrira ici les caractéristiques techniques ayant un impact sur la durabilité des données, en particulier sur les critères de **compacité** (CPO-COM, notamment le ou les algorithme(s) de compression disponibles), **simplicité** (CPO-SIM), **mécanismes de protection** (CPO-PRO), **robustesse** (CPO-ROB), **transparence** (CPO-TRA) et **indépendance / autonomie** (CPO-AUT).
## Métadonnées internes
Lorsque le format peut embarquer des métadonnées internes, qu'elles soient descriptives, de provenance ou techniques, on signalera dans cette section le type d’information et le formalisme de ces métadonnées.
## Outils connus par la BnF
On citera dans cette section les outils que la BnF considère comme particulièrement utiles pour réaliser :
- la caractérisation ;
- la validation du format ;
- et, le cas échéant, la production ou la migration.

On mentionnera  si l'une des versions de l'outil est préférable à une autre.
## Usage ou présence dans les collections de la BnF
Cette section décrit le ou les usage(s) majoritaire(s) du format à la BnF, et signale dans quels cas des fichiers de ce format ont intégré les collections de l'établissement.