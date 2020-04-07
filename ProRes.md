# ProRes ![Statut](https://img.shields.io/badge/-en_cours-yellow)
## Description
ProRes est un codec propriétaire de compression vidéo avec pertes développé par Apple Inc. pour une utilisation en post-production (non pour la diffusion, donc), qui prend en charge jusqu'à la résolution 8K. Il est le successeur de l'Apple Intermediate Codec et a été lancé en 2007 avec Final Cut Studio 2.

Il offre un bon compromis entre qualité et compression.
## Sociabilité
Ce format est très répandu pour la post-production de contenus vidéo, notamment pour le cinéma, mais aussi pour les documentaires et autres programmes destinés à la télévision, particulièrement dans sa famille de profils 422. Quoique moins répandus, ses profils 4444 sont notamment utilisés pour la réalisation de publicités.
## Relations à d’autres formats
ProRes n'est que le codec de compression vidéo ; il est quasiment toujours embarqué dans un conteneur QuickTime (extension de fichier .mov) et le son est encodé en PCM.

Il est de même nature que le codec [Avid DNxHD](https://fr.wikipedia.org/wiki/DNxHD_codec).
## Versions
Selon la qualité souhaitée, on différencie plusieurs profils, dont les principaux sont les suivants :

|  Codec        | Débit moyen<br /><small>1920x1080, 25fps</small>  |
| :------------ | -------------: |
| ProRes 4444   | 275 Mb/s |
| ProRes 422 HQ | 184 Mb/s |
| ProRes 422 LQ | 85 Mb/s  |

## Contenu
Le flux vidéo d'un fichier ProRes peut présenter toutes les tailles, de la SD (720x480 ou 720x576) à la 8K.
## Organisme de maintenance et documentation de référence

Le format n'est pas documenté à proprement parler, mais Apple a dévoilé une partie de sa structure interne dans un [_white paper_](https://www.apple.com/final-cut-pro/docs/Apple_ProRes_White_Paper.pdf).

En outre, le site Multimedia Wiki fournit quelques [informations techniques](https://wiki.multimedia.cx/index.php/Apple_ProRes)

## Identifiants

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q47246311](https://www.wikidata.org/wiki/Q47246311)    |
| Bibliothèque du Congrès  |   Famille des profils 422 : [fdd000389](http://www.loc.gov/preservation/digital/formats/fdd/fdd000389.shtml)  |
| PRONOM        |   [fmt/797](https://www.nationalarchives.gov.uk/PRONOM/fmt/797)     |
## Caractéristiques techniques
Ce codec fournit une compression avec pertes mais sans pertes visuelles. La compacité du format dépendra essentiellement du profil, du nombre d'images par seconde et de la résolution. Bien que relativement lourd (ce qui explique qu'il n'est pas approprié pour la diffusion), il garde suffisamment d'information pour permettre de réaliser le montage.
## Métadonnées internes
Lorsque le format peut embarquer des métadonnées internes, qu'elles soient descriptives ou techniques, on signalera dans cette section le type d’information et le formalisme de ces métadonnées.
## Outils
Depuis 2008, le logiciel Quicktime dispose d'un décodeur gratuit permettant de lire les fichiers ProRes sur un système d'exploitation Windows et Mac.

L'outil d'analyse et d'extraction de métadonnées techniques est [`MediaInfo`](https://mediaarea.net/fr/MediaInfo).

L'outil [`ffmpeg`](https://www.ffmpeg.org/) permet le décodage et la conversion de ce format vers des formats de diffusion du type MP4.

## Format(s) de métadonnées de caractérisation

**MPEG-7** (ne permet pas encore d'exprimer toutes les caractéristiques)

## Usage ou présence dans les collections de la BnF
Quelques exemples existent dans le cadre de don numérique, actuellement dans le SA.

Des partenaires de la BnF (CPV ou CNC) reçoivent ou produisent ce format pour les films numériques.