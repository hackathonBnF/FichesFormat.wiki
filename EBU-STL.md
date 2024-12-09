# EBU-STL ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description

Le format EBU-STL est un format binaire qui fournit le contenu des sous-titres et leur positionnement temporel vis-à-vis d'une vidéo. Il est géré exclusivement par l'EBU (_European Broadcasting Union_), très précisément documenté 

Il permet l'usage de nombreux alphabets par la définition de plusieurs types d'encodage, le positionnement précis des sous-titres ainsi que la subdivision des sous-titres en plusieurs fichiers (par exemple, pour suivre la subdivision en bobines).

Sa grande stabilité et sa standardisation en font un bon candidat pour la préservation, malgré le faible nombre d'outils.

## Qualité et caractéristiques du flux

La principale information sur le flux textuel est son encodage qui, si l'on respecte la norme, ne peut être que sur 5 possibilités : ISO 6937/2-1983/Add.1:1989 (pour les écritures latines), ISO 8859/5-1988 (pour le cyrillique), ISO 8859/6-1987 (pour l'arabe), ISO 8859/7-1987 (pour le grec) ou ISO 8859/8-1988 (pour l'hébreu). 

Il est important de noter que l'encodage "habituel" est donc l'ISO 6937/2-1983/Add.1:1989 qui est un encodage rarement supporté nativement par les langages de programmation et que les diacritiques sont représentés par combinaison de symboles (par exemple, le caractère ê est codé sur 2 octets C3h et 65h). Par ailleurs, les valeurs de 80h à 9Fh sont réservées pour les styles (italiques, soulignés, encadrés) ou le remplissage ("_padding_").

## Sociabilité

Le format EBU-STL est couramment utilisé dans l'industrie broadcast. Il est également utilisé dans la production cinématographique, en particulier en raison de sa compatibilité avec les équipements de diffusion.

## Relations à d’autres formats

Ce format tend à être remplacé par le format [[EBU-TTML]]. Un document standard, le [TECH 3360](https://tech.ebu.ch/docs/tech/tech3360.pdf), explicite la conversion vers ce format.

## Versions

Bien que défini très précisément par l'EBU, des extensions non standards existent en particulier pour accepter l'UTF-8 pour l'encodage des textes.

## Contenu (pour un format conteneur) / Conteneur (pour un format de flux ou « codec »)

## Organisme de maintenance et documentation de référence

Ce format est maintenu par l'EBU (_European Broadcasting Union_).

Le standard est défini dans la [note technique 3264-E](https://tech.ebu.ch/docs/tech/tech3264.pdf) de novembre 1991.

## Identifiants

Extension : `.stl`

Type MIME : `application/x-ebu-stl` (variante non officielle)

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q27979370](https://www.wikidata.org/wiki/Q27979370) |
| PRONOM        |   [fmt/1940](https://www.nationalarchives.gov.uk/PRONOM/fmt/1940)     |
| Just Solve the File Format Problem      |   [EBU_STL](http://fileformats.archiveteam.org/wiki/EBU_STL)     |

## Caractéristiques techniques

Le format est relativement simple (CPO-SIM) puisqu'il tient complètement dans un document de 31 pages et transparent (CPO-TRA).

Comme il s'agit d'un format binaire, il est plutôt compact (CPO-COM), mais pas très robuste (CPO-ROB) puisqu'il n'y a pas de point de reprise et pas de redondances.

Il n'inclut pas de mécanismes de protection (CPO-PRO).

## Métadonnées internes

Le format inclus un en-tête général permettant de fournir de nombreuses informations de langue, de titres, d'auteurs, d'éditeurs et de traducteurs, le cas échéant.

De plus, il est possible de fournir des informations libres en ajoutant des "sous-titres" localisés temporellement avant la date de début de la séquence.

## Outils connus par la BnF

Le format est identifié par les outils Droid ou file.

L'outil d'analyse et d'extraction de métadonnées techniques pour la BnF est [`MediaInfo`](https://mediaarea.net/fr/MediaInfo).

Il est facilement convertible en [[SRT]] avec des scripts.

## Usage ou présence dans les collections de la BnF

Ce format est utilisé à la BnF comme l'un des formats possibles de fourniture des sous-titres pour le dépôt légal.

