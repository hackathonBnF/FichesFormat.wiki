# SRT ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description
Le format SRT (_SubRip Text_) est un format textuel qui fournit le contenu des sous-titres et leur positionnement temporel vis-à-vis d'une vidéo.
Ce format est un standard de fait, associé à l'origine au logiciel SubRip qui permettait l'extraction des vidéos des DVD.
Il est extrêmement simple, lisible et éditable par un humain et a connu plusieurs variantes pour ajouter de l'expressivité (en particulier, les balises de formattage et le positionnement spatial).
Ce format est très répandu pour son usage et tous les outils de manipulation de sous-titres savent le lire.

Son histoire, hors des circuits formels, explique l'absence de spécification formelle et une utilisation libertaire.

Malgré son extrême simplicité qui permet une vérification visuelle et une compréhension immédiate pour un humain, son manque de spécification formelle qui autorise plusieurs extensions syntaxiques rend son usage pour une préservation à long terme incertain.

## Qualité et caractéristiques du flux

Un fichier SRT est un simple concaténation de blocs identiques :

```numéro séquentiel du sous-titre
Temps de départ --> temps de fin
Texte du sous-titre (jusqu'à deux lignes)
[ligne vide]
```

Les temps de départ et de fin sont exprimés en respectant le format HH:MM:SS,sss (on notera l'utilisation de la virgule pour la séparation décimale, marque de l'origine française du format :wink: )

Le texte des sous-titres est en Unicode soit le plus souvent en UTF-8 soit en UTF-16.

Une extension courante permet l'usage des balises `<b>, <i>, <s>, <u>` pour formatter le texte, ainsi que `<font color="">` pour le coloriser.

## Sociabilité

Le format SRT est largement répandu comme format d'échange de sous-titres sur Internet. Il est accepté par toutes les plateformes de streaming, notamment YouTube. De plus, il peut être ajouter à la plupart des logiciels de visualisation de vidéos, notamment VLC.

## Relations à d’autres formats

Ce format est à la base du format WebVTT, promu par le W3C.

## Versions

Depuis la version initiale, les seules évolutions ont concernées l'ajout de style sur le texte via des balises (par analogie avec le HTML), qui peuvent être ignorés par les lecteurs. Le format est donc paradoxalement très stable (CPO-STA).


## Contenu (pour un format conteneur) / Conteneur (pour un format de flux ou « codec »)


## Organisme de maintenance et documentation de référence

Le format n'est pas maintenu par un organisme quelconque et il n'y a pas de documentation formelle.
La page wikipedia de l'outil SubRip en [français](https://fr.wikipedia.org/wiki/SubRip) mais, de façon plus complète, en [anglais](https://en.wikipedia.org/wiki/SubRip) peuvent servir de base de référence.

## Identifiants

Extension : srt

Type MIME : text/plain, text/x-subrip ou application/x-subrip (variantes non officielles)

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q9332294](https://www.wikidata.org/wiki/Q9332294) <br/>[Q105852434](https://www.wikidata.org/wiki/Q105852434) variante en UTF-16   |
|   Bibliothèque du Congrès  |    [fdd000569](https://www.loc.gov/preservation/digital/formats/fdd/fdd000569.shtml)   |
| PRONOM        |   [fmt/1218](https://www.nationalarchives.gov.uk/PRONOM/fmt/1218)     |
| Just Solve the File Format Problem      |   [SubRip_text_file_format](http://fileformats.archiveteam.org/wiki/SubRip_text_file_format)     |

## Caractéristiques techniques

Comme évoqué précédemment, le format est particulièrement simple (**CPO-SIM**), transparent (**CPO-TRA**) et indépendant (**CPO-AUT**).

Comme il s'agit d'un format textuel, il n'est pas très compact (**CPO-COM**) mais peut être, très facilement et très efficacement, compressé sans pertes par des algorithmes de type *Deflate*.

Il n'inclut pas de mécanismes de protection (**CPO-PRO**).

Comme tout format en clair, il est relativement robuste (**CPO-ROB**) puisqu'il est aisé d'ignorer les parties non conformes ou de les réparer à la main avec un simple éditeur de texte.

## Métadonnées internes

## Outils connus par la BnF

Le format est identifié par les outils Droid ou file.

L'outil d'analyse et d'extraction de métadonnées techniques pour la BnF est [`MediaInfo`](https://mediaarea.net/fr/MediaInfo).

Sa production est réalisable avec tous les outils de fabrication ou de manipulation de sous-titres. En particulier, [ffmpeg](https://ffmpeg.org/) peut le prendre comme flux en entrée ou en sortie.

## Usage ou présence dans les collections de la BnF

Ce format est utilisé à la BnF comme format pivot lors des manipulations de fichiers vidéo avec des sous-titres.

