# _Broadcast Wave Format_ (BWF) ![Statut](https://img.shields.io/badge/-en_cours-yellow)

_Note : les termes en **gras** sont ceux des critères de préservation mentionnés dans le document général de recommandations._

## Description
Une présentation succincte de l'histoire et de l’usage du format, ainsi que de son statut : ouvert, c'est-à-dire **documenté** (CPO-DOC) et **libre d'utilisation** (CPO-LIB), ou propriétaire. On y détaille également d'éventuels intitulés alternatifs sous lesquels est connu le format.
## Sociabilité
Une évaluation du niveau d’adoption du format (CPO-SOC), de sa(ses) **communauté(s) d'utilisateurs** et du niveau de support logiciel et matériel (CPO-OUT).
## Relations à d’autres formats
On précise ici
- si le format est une extension, une restriction ou s’inspire simplement d’un autre format ;
- si le format a des ancêtres et/ou des successeurs officiels.
## Versions
S’il a différentes versions successives ayant un impact significatif sur la durabilité des données. On évoquera ici le niveau de **stabilité** (CPO-STA) du format. Si le format définit des profils spécifiques (par exemple, "High profile" pour H.264), en particulier s'ils permettent de déduire l'usage prévu du contenu par le créateur, on les détaillera ici.
## Contenu / Conteneur
On détaille ici la nature des **contenus additionnels embarqués** (CPO-ADD) et leurs usages. La section en lien [Métadonnées internes](#Métadonnées) fournit plus de détails sur ce type de contenu précis.

Dans le cas d'un format conteneur, on précisera les formats ou les codecs embarqués des différents flux de données. Dans le cas d’un codec, on précisera dans quels conteneurs il peut être embarqué, et s’il existe un rapport particulier avec l’un d’eux.
## Organisme de maintenance et documentation de référence
Cette section donne l'identifiant du standard / de la norme décrivant le format ou à défaut son site officiel, ainsi que, le cas échéant, de la documentation additionnelle ou des études exhaustives sur le format dans une perspective de préservation à long terme.
## Identifiants
|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q27526426](https://www.wikidata.org/wiki/Q27526426) pour le format de fichier BWF, version 0<br>[Q27526471](https://www.wikidata.org/wiki/Q27526471) pour le format de fichier BWF, version 1<br>[Q27526504](https://www.wikidata.org/wiki/Q27526504) pour le format de fichier BWF, version 2    |
|   Bibliothèque du Congrès  |    [fdd000356](https://www.loc.gov/preservation/digital/formats/fdd/fdd000356.shtml) pour le format de fichier BWF, version 1<br>[fdd000357](https://www.loc.gov/preservation/digital/formats/fdd/fdd000357.shtml) pour le format de fichier BWF, version 2<br>[fdd000003](https://www.loc.gov/preservation/digital/formats/fdd/fdd000003.shtml) pour le format de fichier BWF, version 1 avec Audio LPCM<br>[fdd000359](https://www.loc.gov/preservation/digital/formats/fdd/fdd000359.shtml) pour le format de fichier BWF, version 2 avec Audio LPCM  |
| PRONOM        |   [fmt/1](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=735) pour le format de fichier BWF, version 0<br>[fmt/2](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=656)  pour le format de fichier BWF, version 1<br>[fmt/527](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=1314)  pour le format de fichier BWF, version 2<br>[fmt/703](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=1502)  pour le format de fichier BWF, version 0 avec Audio LPCM<br>[fmt/704](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=1502)  pour le format de fichier BWF, version 1 avec Audio LPCM<br>[fmt/705](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=1504)  pour le format de fichier BWF, version 2 avec Audio LPCM<br>[fmt/709](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=1508)  pour le format de fichier BWF, version 0 avec Extention<br>[fmt/710](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=1509)  pour le format de fichier BWF, version 1 avec Extention<br>[fmt/711](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=1510)  pour le format de fichier BWF, version 2 avec Extention<br>[fmt/713](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=1512)  pour le format de fichier BWF RF64   |
| Just Solve the File Format Problem      |   [WAVE](http://fileformats.archiveteam.org/wiki/WAVE)      |
## Caractéristiques techniques
On décrira ici les caractéristiques techniques ayant un impact sur la durabilité des données, en particulier sur les critères de **compacité** (CPO-COM, notamment le ou les algorithme(s) de compression disponibles), **simplicité** (CPO-SIM), **mécanismes de protection** (CPO-PRO), **robustesse** (CPO-ROB), **transparence** (CPO-TRA) et **indépendance / autonomie** (CPO-AUT).
## Métadonnées internes
Lorsque le format peut embarquer des métadonnées internes, qu'elles soient descriptives, de provenance ou techniques, on signalera dans cette section le type d’information et le formalisme de ces métadonnées.
## Outils connus par la BnF
Le [module WAVE de l'outil JHOVE](http://jhove.openpreservation.org/modules/wave/) intègre dans son processus de validation des contrôles liés à la [spécification EBU de WAVE, versions 0 à 2](https://tech.ebu.ch/docs/tech/tech3285.pdf), mais ceux-ci se limitent à identifier la version de BWF.

L'outil BWFMetaEdit, développé par MediaArea, permet de visualiser et d'éditer [toutes les métadonnées internes RIFF/WAVE et BWF recommandées par la _Federal Agencies Digital Guidelines Initiative (FADGI)_ pour les métadonnées internes des fichiers BWF issus de la numérisation](http://www.digitizationguidelines.gov/guidelines/digitize-embedding.html).
## Usage ou présence dans les collections de la BnF
Cette section décrit le ou les usage(s) majoritaire(s) du format à la BnF, et signale dans quels cas des fichiers de ce format ont intégré les collections de l'établissement.