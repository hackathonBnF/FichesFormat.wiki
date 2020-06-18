# OpenDocument Text (ODT) ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description
OpenDocument est un format ouvert de données pour les applications bureautiques : traitements de texte, tableurs, présentations, diagrammes, dessins et base de données bureautique (Cf. https://fr.wikipedia.org/wiki/OpenDocument). OpenDocument Text en est la variante dédiée au texte formaté. 

## Sociabilité
Ce format est reconnu par la plupart des logiciels libres d'édition bureautique (openoffice, libreoffice, abiword, kword) ainsi que dans certains logiciels propriétaires (Microsoft Office 2007 et plus, Lotus Symphony).

En France, le format OpenDocument est le seul format recommandé comme format bureautique par le référentiel général d'interopérabilité depuis sa version 2.0 validé le 20 avril 2016.

## Relations à d’autres formats

Attention de ne pas confondre les formats OpenDocument avec le format bureautique de Microsoft&nbsp;: Office Open XML, également norme ISO.

Le format OpenDocument s'inspire largement du format développé pour le logiciel OpenOffice.org développé à l'origine par Sun. Il se base essentiellement sur XML pour le contenu et ZIP pour le conteneur. Il est possible d'embarquer des images dans le document. Dans ce cas la norme recommande (mais n'oblige pas) d'utiliser les formats PNG pour les images matricielles et SVG pour les images vectorielles.

## Organisme de maintenance, documentation de référence et versions
Il s'agit d'un format ouvert et normalisé par OASIS (Organization for the Advancement of Structured Information Standards) depuis mai 2005 (https://www.oasis-open.org/committees/tc_home.php?wg_abbrev=office) et ISO depuis 2006 (https://www.iso.org/standard/43485.html).

Il s'agit de la norme [ISO/IEC 26300](https://www.iso.org/standard/43485.html).

L'OASIS a approuvé la version 1.3 de la spécification le 25 décembre 2019.

|Version|Date OASIS|Date ISO   |
|-------|----------|-----------|
|1.0    |01/05/2005|19/07/2006 |
|1.1    |02/02/2007|11/07/2013 |
|1.2    |29/09/2011|19/06/2015 |
|1.3    |25/12/2019|N/A        |

## Contenu




## Identifiants
On indiquera dans cette section le(s) identifiant(s) correspondant au format dans les registres de formats [_Sustainability of Digital Formats_](https://www.loc.gov/preservation/digital/formats/)  de la _Library of Congress_, [Wikidata](https://www.wikidata.org/), [PRONOM](http://www.nationalarchives.gov.uk/PRONOM/) de _The National Archives_ et le wiki [_Just Solve the File Format Problem_](http://fileformats.archiveteam.org) .

|  Registre                          | Identifiant    |
| :----------------------------------| :------------- |
| Wikidata                           | [Q27203100 (v1.0)](https://www.wikidata.org/wiki/Q27203100) [Q27203404 (v1.1)](https://www.wikidata.org/wiki/Q27203404) [Q27203601 (v1.2)](https://www.wikidata.org/wiki/Q27203601)   |
| Bibliothèque du Congrès            | [fdd000427 (v1.1)](https://www.loc.gov/preservation/digital/formats/fdd/fdd000427.shtml) [fdd000428 (v1.2)](https://www.loc.gov/preservation/digital/formats/fdd/fdd000428.shtml)   |
| PRONOM                             | [fmt/136 (v1.0)](http://www.nationalarchives.gov.uk/PRONOM/fmt/136) [fmt/290 (v1.1)](http://www.nationalarchives.gov.uk/PRONOM/fmt/290) [fmt/291 (v1.2)](http://www.nationalarchives.gov.uk/PRONOM/fmt/291)     |
| Just Solve the File Format Problem | [OpenDocument Text](http://fileformats.archiveteam.org/wiki/OpenDocument_Text)     |

## Caractéristiques techniques
Codecs, encodages, compression et tous autres paramètres ayant un impact sur la durabilité des données.

Un document au format OpenDocument peut exister sous 2 formes&nbsp;:
* un simple fichier XML dit «&nbsp;à plat&nbsp;», n'est pas toujours reconnu par les éditeurs (tels que Microsoft Office 2007 à 2013)&#x202F;;
* une archive au format ZIP contenant plusieurs fichiers XML et éventuellement du contenu binaire tels que des images.

À sa racine, un fichier ODT présente plusieurs fichiers XML&nbsp;:
* content.xml&nbsp;: le contenu à proprement parler du document&#x202F;;
* meta.xml&nbsp;: les métadonnées associées au document&#x202F;;
* settings.xml&nbsp;: des paramètres destinés à l'application pour éditer le document&#x202F;;
* style.xml&nbsp;: la partie «&nbsp;présentation&nbsp;» du document&#x202F;;
* META-INF/manifest.xml&nbsp;: liste de fichiers contenus dans l'archive, avec leur type et éventuellement l'information nécessaire à leur déchiffrement,
un fichier texte&nbsp;:
* mimetype&nbsp;: contient le type mime du document (pour ODT&nbsp;: application/vnd.oasis.opendocument.text),
une imagette&nbsp;:
* Thumbnails/thumbnail.png&nbsp;: afin de se conformer au «&nbsp;Thumbnail Managing Standard (TMS)&nbsp;» de www.freedesktop.org, les imagettes doivent être enregistrées en PNG 8bit non entrelacé avec transparence alpha,
éventuellement des images&nbsp;:
* Pictures/&nbsp;: ce répertoire ne fait pas partie de la norme mais c'est une pratique généralisée&#x202F;; les images présentes dans l'archive devraient être aux formats PNG ou SVG bien qu'il soit possible d'utiliser un format arbitraire.

## Métadonnées internes
Lorsque le format peut embarquer des métadonnées internes, qu'elles soient descriptives ou techniques, on signalera dans cette section le type d’information et le formalisme de ces métadonnées.

## Outils
Outils recommandés par la BnF pour réaliser
- la caractérisation (l’extraction de métadonnées techniques ou de provenance signifiantes),
- la validation (la conformité à la spécification) du format,
- et, le cas échéant, la production ou la conversion.

On mentionnera également si l'une des versions de l'outil est préférable à une autre.

S’il en existe plusieurs pour une même fonction, le ou les outil(s) effectivement utilisé(s) par la BnF est (sont) identifiés par des caractères **gras**.

## Format(s) de métadonnées de caractérisation
Lors du versement de Paquets d'informations dans son magasin numérique, la BnF met en œuvre, pour les fichiers dans des formats qu'elle connaît ou maîtrise, un outil d'analyse (cité dans la section [Outils](#Outils)) qui produit un rapport technique sur le fichier. Ce rapport suit de préférence un formalisme standard qu'on cite ici, avec un lien vers la fiche décrivant le format de métadonnées techniques en question.

_Note : les outils mentionnés ne proposent pas toujours une sortie dans le formalisme souhaité. Il est dans ce cas nécessaire d’opérer une conversion._

## Usage ou présence dans les collections de la BnF
Cette section décrit le ou les usage(s) majoritaires du format à la BnF, et le cas échéant signale dans quels cas des fichiers de ce format ont intégré les collections de l'établissement.