# SRT ![Statut](https://img.shields.io/badge/-à_valider-blue)

## Description
Le format SRT (_SubRip Text_) est un format textuel qui fournit le contenu des sous-titres et leur positionnement temporel vis-à-vis d'une vidéo. C'est un standard de fait, produit à l'origine par le logiciel SubRip qui utilisait des techniques d'OCR pour reconnaître les sous-titres en mode image intégrés dans les vidéos et les DVD. Son histoire, hors des circuits officiels, explique l'absence de spécification formelle et une utilisation libertaire.

Il est extrêmement simple, lisible et éditable par un humain et a connu plusieurs variantes pour ajouter de l'expressivité (en particulier, les balises de formatage et le positionnement spatial).

Malgré son extrême simplicité qui permet une vérification visuelle et une compréhension immédiate pour un humain, son manque de spécification formelle qui autorise plusieurs extensions syntaxiques rend son usage pour une préservation à long terme incertain.

## Qualité et caractéristiques du flux

Le format permet d'encoder un seul flux de sous-titres dans une seule langue.

## Sociabilité

Le format SRT est largement répandu comme format d'échange de sous-titres sur Internet. Il est accepté par toutes les plateformes de streaming, notamment YouTube. De plus, il peut être ajouté à la plupart des logiciels de visualisation de vidéos, notamment VLC.

## Relations à d’autres formats

Ce format est à l'origine du format [[WebVTT]], promu par le W3C.

## Versions

Depuis la version initiale, les seules évolutions ont concerné l'ajout de style sur le texte via des balises (par analogie avec le HTML), qui peuvent être ignorés par les lecteurs. Le format est donc paradoxalement très stable (CPO-STA).

## Conteneur

Le format WebVTT se présente soit dans un fichier dédié, séparé du contenu vidéo associé, soit embarqué dans un fichier conteneur, notamment [MKV](MKV) (voir cet [_Internet draft_](https://datatracker.ietf.org/doc/draft-ietf-cellar-codec/00/)).


## Contenu

Un fichier SRT est une simple concaténation de blocs identiques :

```
numéro séquentiel du sous-titre
Temps de départ --> temps de fin
Texte du sous-titre (jusqu'à deux lignes)
[ligne vide]
```

Les temps de départ et de fin sont exprimés en respectant le format `HH:MM:SS,sss` (on notera l'utilisation de la virgule pour la séparation décimale, marque de l'origine française du format :wink: )

Le texte des sous-titres est en Unicode soit, le plus souvent, en UTF-8 soit en UTF-16.

Une extension courante permet l'usage des balises `<b>, <i>, <s>, <u>` pour formater le texte, ainsi que `<font color="">` pour le coloriser.

## Organisme de maintenance et documentation de référence

Le format n'est pas maintenu par un organisme quelconque et il n'y a pas de documentation formelle.

La page Wikipédia de l'outil SubRip en [français](https://fr.wikipedia.org/wiki/SubRip) mais, de façon plus complète, en [anglais](https://en.wikipedia.org/wiki/SubRip) peuvent servir de base de référence.

## Identifiants

Extension : `.srt`

Type MIME : `text/plain` ou `application/x-subrip` (variante non officielle)

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q9332294](https://www.wikidata.org/wiki/Q9332294) <br/>[Q105852434](https://www.wikidata.org/wiki/Q105852434) variante en UTF-16   |
| Bibliothèque du Congrès  |    [fdd000569](https://www.loc.gov/preservation/digital/formats/fdd/fdd000569.shtml)   |
| PRONOM     |   [fmt/1218](https://www.nationalarchives.gov.uk/PRONOM/fmt/1218)     |
| Just Solve the File Format Problem |   [SubRip_text_file_format](http://fileformats.archiveteam.org/wiki/SubRip_text_file_format)     |

## Caractéristiques techniques

Comme évoqué précédemment, le format est particulièrement simple (**CPO-SIM**), transparent (**CPO-TRA**) et indépendant (**CPO-AUT**).

Comme il s'agit d'un format textuel, il n'est pas très compact (**CPO-COM**) mais peut être, très facilement et très efficacement, compressé sans pertes par des algorithmes de type *Deflate*.

Il n'inclut pas de mécanismes de protection (**CPO-PRO**).

Comme tout format en clair, il est relativement robuste (**CPO-ROB**) puisqu'il est aisé d'ignorer les parties non interprétables ou de les réparer à la main avec un simple éditeur de texte.

## Métadonnées internes

Le format ne définit pas de métadonnées internes.

## Outils connus par la BnF

Le format est identifié par les outils [DROID](https://www.nationalarchives.gov.uk/information-management/manage-information/preserving-digital-records/droid/) et [Unix file](https://fr.wikipedia.org/wiki/File_(Unix)).

L'outil d'analyse et d'extraction de métadonnées techniques pour la BnF est [`MediaInfo`](https://mediaarea.net/fr/MediaInfo).

Sa production est réalisable avec tous les outils de fabrication ou de manipulation de sous-titres textuels. En particulier, [ffmpeg](https://ffmpeg.org/) peut le prendre comme flux en entrée ou en sortie.

## Usage ou présence dans les collections de la BnF

Ce format est utilisé à la BnF comme format pivot lors des manipulations de fichiers vidéo avec des sous-titres.

