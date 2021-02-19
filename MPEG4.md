# MPEG-4 (conteneur) ![Statut](https://img.shields.io/badge/-en_cours-yellow)

Positionner l'un des statut d'avancement à côté du titre en recopiant le code fourni :
* ![Statut](https://img.shields.io/badge/-en_cours-yellow) `![Statut](https://img.shields.io/badge/-en_cours-yellow)`
* ![Statut](https://img.shields.io/badge/-à_valider-blue) `![Statut](https://img.shields.io/badge/-à_valider-blue)`
* ![Statut](https://img.shields.io/badge/-validée-success) `![Statut](https://img.shields.io/badge/-validée-success)`

_Note : les termes en **gras** sont ceux des critères de préservation mentionnés dans le document général de recommandations._

## Description
Le format **MP4** ou **MPEG-4 part 14** est un format conteneur pour des contenus multimédia.
 
Le format de fichier MP4 connu sous le nom de "version 1" a été publié en 2001 sous la référence [ISO/IEC 14496-1:2001](https://www.iso.org/standard/34903.html), en tant que révision du MPEG-4 Partie 1 : Systems. 
En 2003, la première version du format de fichier MP4 a été révisée et remplacée par le format de fichier MPEG-4 Partie 14 : Format de fichier MP4 ([ISO/IEC 14496-14:2003](https://www.iso.org/fr/standard/38538.html)), communément appelé format de fichier MPEG-4 "version 2". 
Le format de fichier MP4 a été généralisé dans le format ISO Base Media File ([ISO/IEC 14496-12:2004](https://www.iso.org/fr/standard/38539.html) ou [ISO/IEC 15444-12:2004](https://www.iso.org/fr/standard/38612.html)), qui définit une structure générale pour les fichiers médias.

Le conteneur MP4 principalement spécifié par la norme de fichier média ISO/IEC 14496-12 est directement basé sur le format de fichier QuickTime.  MPEG-4 Partie 14 est essentiellement identique au format de fichier QuickTime, mais spécifie formellement la prise en charge des descripteurs d'objets initiaux (IOD) et d'autres caractéristiques MPEG.

Ce format permet d'embarquer plusieurs pistes (tracks) qui peuvent contenir des données de plusieurs types : audio, vidéo, images texte (en particulier, pour les sous-titres). Comme la plupart des formats de conteneurs modernes, il permet le streaming sur Internet.

L’extension de fichier officielle est **.mp4**. 
Il possède également d'autres extensions de fichiers telles que .m4v, .m4p, .m4b, .m4e, m4r et m4a 

## Sociabilité
Une évaluation du niveau d’adoption du format, de sa(ses) **communauté(s) d'utilisateurs** et du niveau de support logiciel et matériel.
## Relations à d’autres formats
On précise ici
- si le format est une extension, une restriction ou s’inspire simplement d’un autre format,
- dans le cas d'un codec, s'il a une relation particulière avec un format conteneur donné,
- si le format a des ancêtres et/ou des successeurs officiels.
## Versions
S’il a différentes versions ayant un impact significatif sur la durabilité des données. On évoquera ici le niveau de **stabilité** du format.
## Contenu
_On détaille ici la nature des **contenus additionnels embarqués** et leurs usages. La section en lien [Métadonnées internes](#Métadonnées) fournit plus de détails sur ce type de contenu précis.

Dans le cas d'un format conteneur, on précisera les formats ou les codecs embarqués des différents flux de données._

Le format MPEG-4 peut embarquer des flux vidéo au format [H.264](H264), [MPEG-1/2 layer II](https://en.wikipedia.org/wiki/MPEG-1_Audio_Layer_II) et [MPEG-1/2 layer III](MP3).
## Organisme de maintenance et documentation de référence
Cette section donne l'identifiant du standard / de la norme décrivant le format ou à défaut son site officiel.
## Identifiants
On indiquera dans cette section le(s) identifiant(s) correspondant au format dans les registres de formats [_Sustainability of Digital Formats_](https://www.loc.gov/preservation/digital/formats/)  de la _Library of Congress_, [Wikidata](https://www.wikidata.org/), [PRONOM](http://www.nationalarchives.gov.uk/PRONOM/) de _The National Archives_ et le wiki [_Just Solve the File Format Problem_](http://fileformats.archiveteam.org) .

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q336316](https://www.wikidata.org/wiki/Q336316)   |
|   Bibliothèque du Congrès  |    [fdd000155](https://www.loc.gov/preservation/digital/formats/fdd/fdd000155.shtml)   |
| PRONOM        |   [fmt/199](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=924)     |
| Just Solve the File Format Problem      |   [XXX](http://fileformats.archiveteam.org/wiki/)     |
## Caractéristiques techniques
On décrira ici les caractéristiques techniques ayant un impact sur la durabilité des données, en particulier sur les critères de **compacité** (algorithme(s) de compression disponibles), **simplicité**, **mécanismes de protection**, **résilience**, **transparence** et **indépendance**.
## Métadonnées internes
Lorsque le format peut embarquer des métadonnées internes, qu'elles soient descriptives ou techniques, on signalera dans cette section le type d’information et le formalisme de ces métadonnées.
## Outils connus par la BnF
Outils utiles pour réaliser
- la caractérisation (l’extraction ou le calcul de métadonnées techniques, descriptives et/ou de provenance),
- la validation (la conformité à la spécification) du format,
- et, le cas échéant, la production ou la conversion.

Les outils mentionnés sont ceux que la BnF a testés. Le cas échéant, on précisera lesquels parmi ces outils sont effectivement mis en œuvre par l'institution.

On mentionnera également si l'une des versions de l'outil est préférable à une autre.
## Format(s) de métadonnées de caractérisation
Lors du versement de Paquets d'informations dans son magasin numérique, la BnF met en œuvre, pour les fichiers dans des formats qu'elle connaît ou maîtrise, un outil d'analyse (cité dans la section [Outils](#Outils)) qui produit un rapport technique sur le fichier. Ce rapport suit de préférence un formalisme standard qu'on cite ici, avec un lien vers la fiche décrivant le format de métadonnées techniques en question.

_Note : les outils mentionnés ne proposent pas toujours une sortie dans le formalisme souhaité. Il est dans ce cas nécessaire d’opérer une conversion._
## Usage ou présence dans les collections de la BnF
Cette section décrit le ou les usage(s) majoritaires du format à la BnF, et le cas échéant signale dans quels cas des fichiers de ce format ont intégré les collections de l'établissement.