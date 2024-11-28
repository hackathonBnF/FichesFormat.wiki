# Universal Disk Format (UDF) ![Statut](https://img.shields.io/badge/-en_cours-yellow)

_Note : les termes en **gras** sont ceux des critères de préservation mentionnés dans le document général de recommandations._

## Description

UDF (Universal Disk Format) est un système de fichiers ouvert (CPO-LIB) utilisé pour porter les fichiers sur des supports optiques (CD, DVD, Bluray, etc.), qu'ils soient inscriptibles (CD-R par exemple), réinscriptibles, ou non (disques pressés). Il peut également être utilisé sur d'autres type de supports tels que les mémoires flash (clé USB) ou même disques durs.

Il est conçu un système interopérable et est de fait très bien supporté par la quasi totalité des systèmes d'exploitation.

UDF est un sous-ensemble de la norme [ISO/IEC&nbsp;13346](https://www.iso.org/fr/standard/26783.html) (International Organization for Standardization), elle-même étant la forme internationale de la norme [ECMA-167](https://ecma-international.org/publications-and-standards/standards/ecma-167/) (European Computer Manufacturers Association). UDF a été développé par l'OSTA ([Optical Storage Technology Association](https://en.wikipedia.org/wiki/Optical_Storage_Technology_Association)) dans le but de minimiser les coûts et la complexité d'implémenter ISO/IEC&nbsp;13346, et de faciliter l'échange de données. Depuis 2022, la propriété de la spécification UDF a été transférée de l'[OSTA](http://www.osta.org/specs/) à l'[ECMA](https://ecma-international.org/).

## Sociabilité
UDF est notamment le système de fichiers officiel utilisé pour les DVD Vidéos et Audio.

UDF est un système de fichiers supporté par de nombreux systèmes d'exploitation : AIX, AmigaOS, BeOS/magnussoft/ZETA/Haiku, OS/2, FreeBSD, Linux kernel (2.6.0-2.6.25, 2.6.26 et suivant, Mac OS (8.1-8.5, 8.6, 9, X 10.0-10.3,10.5 et suivant), NetBSD, OpenBSD, Solaris, DOS, FreeDOS, [Windows](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-fscc/d4bc551b-7aaf-4b4f-ba0e-3a75e7c528f0?redirectedfrom=MSDN) (3.11, 95, 98, Me, 2000, XP, Server 2003, Vista, 7 et suivant).

[Tableau des systèmes d'exploitation compatibles UDF](https://en.wikipedia.org/wiki/Universal_Disk_Format) (Wikipédia)

Concernant le support matériel, tous les lecteurs de DVD Vidéo savent utiliser UDF.
(**Sources/Vérifier**)

Une évaluation du niveau d’adoption du format (CPO-SOC), de sa(ses) **communauté(s) d'utilisateurs** et du niveau de support logiciel et matériel (CPO-OUT).
## Relations à d’autres formats

UDF partage une partie de sa structure avec le système de fichiers ISO-9660 (volume descriptor). Dans sa version 1.5, il définit le format UDF Bridge qui permet d'incorporer un système de fichiers ISO-9660 qui partage ses données avec le système de fichiers UDF présent sur le même support. Concrètement cela permet d'utiliser le support à la fois en tant que système UDF et en tant que système ISO-9660 pour les systèmes qui ne le supportent pas.

Presque tous les disques DVD-Vidéo utilisent le format **UDF Bridge**, qui est une combinaison des systèmes de fichiers DVD **MicroUDF** (un sous-ensemble d'UDF 1.02) et ISO 9660. Le format UDF Bridge offre une compatibilité descendante pour les systèmes d'exploitation qui ne prennent en charge que la norme ISO 9660. Tous les lecteurs DVD lisent le système de fichiers UDF d'un disque DVD-Vidéo et ignorent le système de fichiers ISO 9660. Les DVD-Vidéos doivent respecter la version 1.02 de la spécification (qui n'est pas remise en cause par UDF Bridge).

## Versions

|  Révision |    Date   |   Fonctionnalités majeures    |
| :-----------| :------------- | :------------- |
| [1.00](http://www.osta.org/specs/pdf/udf100.pdf)   | 24-10-1995 |   Version originale.   |   
| [1.01](http://www.osta.org/specs/pdf/udf101.pdf)   | 03-11-1995 |   Ajout de l'annexe DVD et quelques modifications mineures.   | 
| [1.02](http://www.osta.org/specs/pdf/udf102.pdf)   | 30-08-1996 |   Prend en compte les médias en lecture seulement et les disques durs. Ce format est utilisé par les disques DVD-Vidéo.   |
| [1.50](http://www.osta.org/specs/pdf/udf150.pdf)   | 04-02-1997 |   L'ajout de la prise en charge de la réinscriptibilité (virtuelle) sur les supports CD-R/DVD-R par l'introduction de la structure VAT. Ajout de tables de compensation (sparing tables) pour la gestion des erreurs sur les supports réinscriptibles tels que les CD-RW, DVD-RW et DVD+RW. Ajout d'un pont UDF « UDF Bridge ».   |
| [2.00](http://www.osta.org/specs/pdf/udf200.pdf)   | 03-04-1998 |   Ajout de la prise en charge des fichiers de flux (stream files) et des fichiers en temps réel (pour l'enregistrement de DVD) et simplification de la gestion des répertoires. Prise en charge du VTA (Virtual Allocation Table).   |
| [2.01](http://www.osta.org/specs/pdf/udf201.pdf)   | 15-03-2000 |   Principalement une version de correction de bogues de l'UDF 2.00.   |
| [2.50](http://www.osta.org/specs/pdf/udf250.pdf)   | 30-04-2003 |   Ajout de la partition de métadonnées (Metadata Partition) facilitant la mise en cluster des métadonnées, la récupération en cas de panne et la duplication optionnelle des informations du système de fichiers. Ce format est utilisé par certaines versions de disques Blu-rays et par la plupart des disques HD-DVD.   |
| [2.60](http://www.osta.org/specs/pdf/udf260.pdf)   | 01-03-2005 |   Ajout de la méthode Pseudo OverWrite pour les lecteurs prenant en charge la capacité de pseudo-écriture sur des supports enregistrables séquentiellement. Compatibilité en lecture seule avec les implémentations UDF 2.50. (Certains Blu-ray utilisent ce format).   |
| [Secure UDF](http://www.osta.org/specs/pdf/SecureUDF_1_00.pdf)   | 26-02-2002 | Permet de garantir que les informations sensibles sont dissimulées aux utilisateurs.    |

Le format est stable (CPO-STA), n'ayant pas évolué depuis 2005.

## Contenu (pour un format conteneur) / Conteneur (pour un format de flux ou « codec »)

En tant que système de fichiers, UDF ne restreint pas la nature du contenu. Pour un usage de type DVD-Vidéo, la spécification liste en revanche des répertoires et fichiers obligatoires (répertoire VIDEO_TS et fichier VIDEO_TS.IFO). Il reste possible d'y ajouter toute sorte de fichiers (CPO-ADD).

La spécification UDF décrit le paramétrage du système de fichier et son organisation vis-à-vis des supports physiques, mais ne s'attarde pas sur le contenu lui-même, qui peut faire l'objet de sa propre spécification comme pour les DVD-Vidéo et Audio.

## Organisme de maintenance et documentation de référence

Depuis 2022, la spécification est devenue propriété de l'ECMA, qui en a republié les différentes versions en 2023 sous le nom de ECMA TR/112.

* **ECMA** : [ECMA TR/112](https://ecma-international.org/publications-and-standards/technical-reports/ecma-tr-112/) - Universal Disk Format (UDF) specification - 1st edition, December 2023

|  Partie |   Spécification    |
| :-----------| :------------- |
| ECMA TR/112 [Part 1](https://ecma-international.org/wp-content/uploads/ECMA_TR-112-1_1st_edition_december_2023.pdf) | General |
| ECMA TR/112 [Part 2](https://ecma-international.org/wp-content/uploads/ECMA_TR-112-2_1st_edition_december_2023.pdf) | UDF specification revision 2.60 |
| ECMA TR/112 [Part 3](https://ecma-international.org/wp-content/uploads/ECMA_TR-112-3_1st_edition_december_2023.pdf) | UDF specification revision 2.50 |
| ECMA TR/112 [Part 4](https://ecma-international.org/wp-content/uploads/ECMA_TR-112-4_1st_edition_december_2023.pdf) | UDF specification revision 2.01 |
| ECMA TR/112 [Part 5](https://ecma-international.org/wp-content/uploads/ECMA_TR-112-5_1st_edition_december_2023.pdf) | UDF specification revision 2.00 |
| ECMA TR/112 [Part 6](https://ecma-international.org/wp-content/uploads/ECMA_TR-112-6_1st_edition_december_2023.pdf) | UDF specification revision 1.50 |
| ECMA TR/112 [Part 7](https://ecma-international.org/wp-content/uploads/ECMA_TR-112-7_1st_edition_december_2023.pdf) | UDF specification revision 1.02 |
| ECMA TR/112 [Part 8](https://ecma-international.org/wp-content/uploads/ECMA_TR-112-8_1st_edition_december_2023.pdf) | Secure UDF specification revision 1.00 |

Voici une traduction de l'introduction d'ECMA TR/112 qui retrace l'historique d'UDF&nbsp;:
> En 1992, l'Ecma a normalisé l'ECMA-167, qui spécifie les volumes et les structures de fichiers pour l'échange de fichiers, en considérant que les futures normes de volumes et de structures de fichiers se conformeraient à ce cadre, plutôt que de créer un autre format incompatible.
L'Ecma a proposé l'ECMA-167 à l'ISO/IEC JTC 1 en vue d'une normalisation internationale selon la procédure accélérée.
Au cours de cette normalisation internationale, l'ECMA-167 a fait l'objet d'une deuxième édition en 1994, et l'ISO/CEI 13346, équivalente à la deuxième édition, a été publiée en 1995.
> De 1992 à 2006, l'Optical Storage Technology Association (OSTA) a développé la spécification Universal Disk Format (UDF), qui est un sous-ensemble pratique de l'ECMA-167, afin de maximiser l'échange de données et de minimiser le coût et la complexité de la mise en œuvre de l'ECMA-167. En 1997, une troisième édition de l'ECMA-167 a été publiée en même temps que la révision de la spécification UDF.
En 2022, l'OSTA a transféré les droits d'auteur à l'Ecma pour que la spécification UDF soit utilisable en permanence avec l'ECMA-167.

* [ECMA-167 - 3rd Edition](https://ecma-international.org/publications-and-standards/standards/ecma-167/) Volume and file structure for write-once and rewritable media using non-sequential recording for information interchange (Juin 1997)

* [ISO/IEC&nbsp;13346](https://www.iso.org/fr/standard/26783.html) Volume and file structure of write-once and rewritable media using non-sequential recording for information interchange (1995)

|  Partie    |   Spécification    |
| :------------- | :------------- |
| [ISO/IEC 13346-1:1995](https://www.iso.org/standard/26783.html) | Volume and file structure of write-once and rewritable media using non-sequential recording for information interchange (1995) |
| [ISO/IEC 13346-2:1999](https://www.iso.org/standard/29942.html) | Volume and file structure of write-once and rewritable media using non-sequential recording for information interchange - Part 2: Volume and boot block recognition |
| [ISO/IEC 13346-3:1999](https://www.iso.org/standard/29943.html) | Volume and file structure of write-once and rewritable media using non-sequential recording for information interchange - Part 3: Volume structure |
| [ISO/IEC 13346-4:1999](https://www.iso.org/standard/29944.html) | Volume and file structure of write-once and rewritable media using non-sequential recording for information interchange - Part 4: File structure |
| [ISO/IEC 13346-5:1995](https://www.iso.org/standard/26787.html) | Volume and file structure of write-once and rewritable media using non-sequential recording for information interchange - Part 5: Record structure |

---
Cette section donne l'identifiant du standard / de la norme décrivant le format ou à défaut son site officiel, ainsi que, le cas échéant, de la documentation additionnelle ou des études exhaustives sur le format dans une perspective de préservation à long terme.

Chaque ressource web doit avoir été collectée par Internet Archive ; la référence doit mentionner à la fois la ressource dans cet entrepôt et l'URL actuelle de la ressource. Ex. : 
* Spécification du DSF : _DSF File Format Specification_, Sony, v. 1.01 [URL actuelle](https://dsd-guide.com/sites/default/files/white-papers/DSFFileFormatSpec_E.pdf), [version archivée](https://web.archive.org/web/20220623042026/https://dsd-guide.com/sites/default/files/white-papers/DSFFileFormatSpec_E.pdf).

Dans le cas où l'URL n'a pas été collectée par IA, se rendre sur [le site](https://web.archive.org/) et demander la collecte en entrant l'URL dans la fenêtre de texte en bas à droite, intitulée "Save page now".

## Identifiants
On indiquera dans cette section le(s) identifiant(s) correspondant au format dans les registres de formats [_Sustainability of Digital Formats_](https://www.loc.gov/preservation/digital/formats/)  de la Bibliothèque du Congrès, [Wikidata](https://www.wikidata.org/), [PRONOM](http://www.nationalarchives.gov.uk/PRONOM/) de _The National Archives_ et le wiki [_Just Solve the File Format Problem_](http://fileformats.archiveteam.org).

**recherches Luc**

- Filename extension:	**.iso**

- Internet Media Type:	application/x-iso9660-image

- Filename extensions:	**.iso** ; **.udf**

- Internet media type:	application/vnd.efi.iso

Siyuan, Fu (24 January 2017). "application/vnd.efi.iso". IANA. Retrieved 18 July 2023.
https://www.iana.org/assignments/media-types/application/vnd.efi.iso


https://www.digipres.org/formats/extensions/#*.udf

https://www.digipres.org/formats/extensions/#*.iso

--

Extension(s) : on indique ici la ou les extensions officielles ou fréquemment utilisées.

Type(s) MIME : si la fiche décrit un format de fichiers (et non un format de flux, audio ou vidéo en particulier), on indique ici le(s) types MIME, en signalant leur caractère officiel (inscrit à l'IANA) ou non.

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q853645](https://www.wikidata.org/wiki/Q853645)    |
|   Bibliothèque du Congrès  |    [fdd000348](https://www.loc.gov/preservation/digital/formats/fdd/fdd000348.shtml)   |
| PRONOM        |   [fmt/1738](https://www.nationalarchives.gov.uk/PRONOM/fmt/1738)     |
| Just Solve the File Format Problem      |   [Universal_Disk_Format](http://fileformats.archiveteam.org/wiki/Universal_Disk_Format)<br> [ISO_image](http://fileformats.archiveteam.org/wiki/ISO_image)|

## Caractéristiques techniques
On décrira ici les caractéristiques techniques ayant un impact sur la durabilité des données, en particulier sur les critères de **compacité** (CPO-COM, notamment le ou les algorithme(s) de compression disponibles), **simplicité** (CPO-SIM), **mécanismes de protection** (CPO-PRO), **robustesse** (CPO-ROB), **transparence** (CPO-TRA) et **indépendance / autonomie** (CPO-AUT).
## Métadonnées internes
Lorsque le format peut embarquer des métadonnées internes, qu'elles soient descriptives, de provenance ou techniques, on signalera dans cette section le type d’information et le formalisme de ces métadonnées.
## Outils connus par la BnF

Dans le cas de DVD-Vidéo déjà dématérialisés par la commande xcopy complétée par une suppression de la protection du DVD par le logiciel [AnyDVD](https://www.redfox.bz/fr/anydvdhd.html), la commande mkisofs, de la suite [cdrtools](https://archive.framalibre.org/article1453.html) est préférée pour réaliser l’opération.



On citera dans cette section les outils que la BnF considère comme particulièrement utiles pour réaliser :
- la caractérisation ;
- la validation du format ;
- et, le cas échéant, la production ou la migration.

On mentionnera  si l'une des versions de l'outil est préférable à une autre.
## Usage ou présence dans les collections de la BnF

Le format ISO-UDF est utilisé par la BnF comme format de copie de conservation et de diffusion pour certains de documents multimédias sur supports ainsi que pour les DVD-Vidéo.

Cette section décrit le ou les usage(s) majoritaire(s) du format à la BnF, et signale dans quels cas des fichiers de ce format ont intégré les collections de l'établissement.