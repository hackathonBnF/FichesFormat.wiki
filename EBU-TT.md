# EBU-TT ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description

Le format EBU-TT est un format textuel basé sur XML qui fournit le contenu des sous-titres et leur positionnement temporel vis-à-vis d'une vidéo. Il est géré exclusivement par l'EBU (_European Broadcasting Union_), mais il s'agit d'un profil du format TTML v1 du W3C.

Basé sur XML, il prend totalement en charge l'encodage des caractères (généralement en UTF-8) et offre un large éventail d'éléments pour définir le style, le positionnement et la langue des sous-titres. Il peut même embarquer plusieurs langues dans le même fichier.

Sa grande stabilité et sa standardisation en font un bon candidat pour la préservation.

## Qualité et caractéristiques du flux

Un fichier EBU-TT utilise la syntaxe XML et comprend des balises pour décrire différentes composantes des sous-titres. La balise `<tt>` englobe tout le document, et les balises `<p>` définissent les paragraphes de texte avec des attributs de temps (`begin` et `end`) pour spécifier la synchronisation.

Par ailleurs, des espaces de noms séparés permettent de prendre en charge les différents aspects : paramètres, styles, métadonnées

## Sociabilité

Le format EBU-TT est souvent utilisé dans des environnements web, des applications multimédias et des services de streaming. Son formalisme XML lui permet d'intégrer des workflows de production.

## Relations à d’autres formats

Ce format hérite directement des travaux du W3C sur le format [TTML v1](https://www.w3.org/TR/ttml1/).

Il est conçu pour remplacer le format binaire [[EBU-STL]].

## Versions

NA

## Contenu (pour un format conteneur) / Conteneur (pour un format de flux ou « codec »)

## Organisme de maintenance et documentation de référence

Ce format est maintenu par l'EBU (_European Broadcasting Union_).

Le standard est défini dans une série de notes sur le format EBU-TT.

On retiendra principalement la partie 1 dans la note technique 3350 : [Part 1: _EBU-TT Subtitling format definition_](https://tech.ebu.ch/docs/tech/tech3350.pdf) de novembre 1991,
ainsi que les spécificités pour la distribution dans la note technique 3380 : [EBU-TT-D: Subtitling Distribution Format](https://tech.ebu.ch/docs/tech/tech3380.pdf) de mai 2018.

## Identifiants

Extension : `.ttml`

Type MIME : `application/ttml+xml` (variante non officielle)

Espace de noms principal :  `http://www.w3.org/ns/ttml`

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q27979371](https://www.wikidata.org/wiki/Q27979371) |
| Just Solve the File Format Problem      |   [EBU_Timed_Text](http://fileformats.archiveteam.org/wiki/EBU_Timed_Text)     |

## Caractéristiques techniques

Le format est assez complexe (CPO-SIM) puisqu'il est basé sur XML et utilise de nombreux espaces de nom mais il reste transparent (CPO-TRA).

S'agissant d'un format basé sur XML, le format est verbeux (CPO-COM), mais assez très robuste (CPO-ROB) du fait de la redondance d'information et du caractère textuel du flux qui permet de le contrôler et potentiellement de le corriger.

Il n'inclut pas de mécanismes de protection (CPO-PRO).

## Métadonnées internes

Le format prévoit un espace de noms complet permettant de fournir de nombreuses informations de langue, de titres, d'auteurs, d'éditeurs et de traducteurs, le cas échéant. Une note technique 3390, [Part M: Metadata Definitions](https://tech.ebu.ch/docs/tech/tech3390.pdf) est dédié à cet aspect. 

## Outils connus par la BnF

Tous les outils permettant de contrôler ou manipuler le XML sont utilisables directement.

L'outil d'analyse et d'extraction de métadonnées techniques pour la BnF est [`MediaInfo`](https://mediaarea.net/fr/MediaInfo).

## Usage ou présence dans les collections de la BnF

Ce format est utilisé à la BnF comme l'un des formats possibles de fourniture des sous-titres pour le dépôt légal.

