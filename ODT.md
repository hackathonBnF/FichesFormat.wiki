# OpenDocument Text (ODT) ![Statut](https://img.shields.io/badge/-validée-success)

## Description
[OpenDocument](https://fr.wikipedia.org/wiki/OpenDocument) (ODF) est un format de données pour les applications bureautiques : traitement de texte, tableur, logiciel de présentation, de diagramme, de dessin et base de données bureautique. OpenDocument Text en est la variante dédiée au texte formaté. Il s'agit d'un format ouvert (CPO-DOC, CPO-LIB) : les entreprises Sun Microsystems et IBM, qui ont contribué au format, se sont engagées à ne pas restreindre par brevet l'utilisation du format.

## Sociabilité
Ce format est reconnu par la plupart des logiciels libres d'édition bureautique ([OpenOffice](https://fr.wikipedia.org/wiki/Apache_OpenOffice), [LibreOffice](https://fr.wikipedia.org/wiki/LibreOffice), [AbiWord](https://fr.wikipedia.org/wiki/AbiWord), [KWord](https://fr.wikipedia.org/wiki/KWord),&nbsp;…). Certains logiciels propriétaires assurent une compatibilité partielle ([Microsoft Office](https://fr.wikipedia.org/wiki/Microsoft_Office) 2007 et versions suivantes, [Lotus Symphony](https://fr.wikipedia.org/wiki/IBM_Lotus_Symphony), [Google Docs](https://fr.wikipedia.org/wiki/Google_Docs,_Sheets,_Slides_et_Forms),&nbsp; etc.).

En France, le format OpenDocument est le seul format recommandé comme format bureautique par le [référentiel général d'interopérabilité](https://numerique.gouv.fr/uploads/Referentiel_General_Interoperabilite_V2.pdf) depuis sa version 2.0 validée le 2 décembre 2015.

Un très grand nombre d'institutions de conservation (Bibliothèque et Archives Canada, _National Archives and Records Administration_ aux États-Unis, etc.) le mentionnent comme format préféré pour le contenu textuel.

En outre, des institutions telles que l'OTAN, l'Union européenne, le gouvernement britannique, etc., l'acceptent voire l'exigent comme format préféré pour les documents bureautiques.
## Relations à d’autres formats

Attention de ne pas confondre les formats OpenDocument avec le format bureautique de Microsoft&nbsp;: [Office Open XML](https://fr.wikipedia.org/wiki/Office_Open_XML), tous les deux étant des normes ISO.

Le format OpenDocument s'inspire largement du format créé pour le logiciel [OpenOffice.org](https://fr.wikipedia.org/wiki/OpenOffice.org) développé à l'origine par Sun. Il se base essentiellement sur XML pour le contenu, ce qui le rend relativement lisible par l'humain, et [ZIP](ZIP) pour le conteneur. Il est possible d'embarquer des images dans le document. Dans ce cas la norme recommande (mais n'oblige pas) d'utiliser les formats PNG pour les images matricielles et SVG pour les images vectorielles.

## Organisme de maintenance, documentation de référence et versions
Il s'agit d'un format ouvert et [normalisé par OASIS (Organization for the Advancement of Structured Information Standards)](https://www.oasis-open.org/committees/tc_home.php?wg_abbrev=office) depuis mai 2005 et par l'ISO depuis 2006 sous l'identifiant [ISO/IEC 26300](https://www.iso.org/standard/43485.html).

|Version|Date OASIS|Date ISO   |
|-------|----------|-----------|
|1.0    |01/05/2005|19/07/2006 |
|1.1    |02/02/2007|11/07/2013 |
|1.2    |29/09/2011|19/06/2015 |
|1.3    |23/06/2021|N/A        |
|1.4    |03/12/2025|N/A        |

La _British Library_ a réalisé une évaluation de ce format pour la préservation à long terme, accessible sur https://wiki.dpconline.org/images/c/c6/ODT_Assessment-v1.pdf.
## Contenu
Un document au format OpenDocument peut exister sous deux formes&nbsp;:
* généralement, un conteneur au format [ZIP](ZIP) embarquant plusieurs fichiers XML et éventuellement du contenu binaire tel que des images ;
* plus rarement, un simple fichier XML dit «&nbsp;à plat&nbsp;», signalé par l'extension `.fodt`. Cette forme n'est pas toujours reconnue par les logiciels d'édition (tels que Microsoft Office 2007 à 2013).

Un fichier ODT présente obligatoirement un fichier XML&nbsp;: `META-INF/manifest.xml` qui contient la liste de fichiers contenus dans le conteneur, avec leur type MIME et éventuellement l'information nécessaire à leur décompression ou leur déchiffrement.

Un fichier ODT comporte optionnellement (mais sa présence est fortement conseillée) un fichier `mimetype` qui contient le type MIME du document (pour ODT&nbsp;: `application/vnd.oasis.opendocument.text`).

Le contenu est réparti dans les fichiers :
* content.xml&nbsp;: le contenu à proprement parler du document&#x202F;;
* meta.xml&nbsp;: les métadonnées associées au document&#x202F;;
* settings.xml&nbsp;: des paramètres destinés à l'application pour éditer le document&#x202F;;
* style.xml&nbsp;: la partie «&nbsp;présentation&nbsp;» du document.

On peut trouver également&nbsp;:
* Thumbnails/thumbnail.png&nbsp;: une imagette enregistrée en PNG&#x202F;;
* éventuellement des images dans Pictures/&nbsp;: ce répertoire ne fait pas partie de la norme mais relève d'une pratique généralisée&#x202F;; les images contenues dans ce répertoire devraient être au format PNG ou SVG bien qu'il soit possible d'utiliser tout autre format.

## Identifiants

Extensions : `.odt`, `.fodt` (version sous forme d'XML seul), `.ott` (modèle de document).

Types MIME : `application/vnd.oasis.opendocument.text`, `application/vnd.oasis.opendocument.text-template` (modèle de document).

|  Registre                          | Identifiant    |
| :----------------------------------| :------------- |
| Wikidata                           | [Q27203100](https://www.wikidata.org/wiki/Q27203100) (v. 1.0) [Q27203404](https://www.wikidata.org/wiki/Q27203404) (v. 1.1) [Q27203601](https://www.wikidata.org/wiki/Q27203601) (v. 1.2)   |
| Bibliothèque du Congrès            | [fdd000427](https://www.loc.gov/preservation/digital/formats/fdd/fdd000427.shtml) (v. 1.1) [fdd000428](https://www.loc.gov/preservation/digital/formats/fdd/fdd000428.shtml) (v. 1.2) |
| PRONOM                             | [fmt/136](http://www.nationalarchives.gov.uk/PRONOM/fmt/136) (v. 1.0) [fmt/290](http://www.nationalarchives.gov.uk/PRONOM/fmt/290) (v. 1.1) [fmt/291](http://www.nationalarchives.gov.uk/PRONOM/fmt/291) (v. 1.2)    |
| Just Solve the File Format Problem | [OpenDocument_Text](http://fileformats.archiveteam.org/wiki/OpenDocument_Text)     |

## Caractéristiques techniques

Le format ODF gère les marques de révision et la signature numérique à partir de sa version ODF 1.2.

Fondé sur le conteneur ZIP, le format ODT bénéficie des mécanismes de gestion d'intégrité de ZIP. Sa **robustesse** (CPO-ROB) est donc considérée comme satisfaisante. Seule la méthode de compression sans perte [_Deflate_](https://fr.wikipedia.org/wiki/Deflate) est autorisée.

**Dépendances** (CPO-AUT) :
* Un document ODT peut inclure les polices utilisées dans le texte afin de le rendre autonome, mais tous les outils, par exemple Apache OpenOffice, n'autorisent pas cette opération.
* Les fichiers complémentaires (de type images ou autres) peuvent être inclus dans le conteneur ZIP ou simplement référencés. Selon la version de l'outil utilisée, un copier-coller d'une image dans un document ODT peut ne résulter qu'en une référence à l'URI de l'image, et non à l'inclusion de l'image elle-même.

**Mécanismes de protection** (CPO-PRO) : les fichiers ODF peuvent être aisément chiffrés en sélectionnant une option d'enregistrement dans OpenOffice.org et LibreOffice. Les fichiers ainsi chiffrés ne sont plus lisibles par les outils d'analyse cités plus bas qui renverront donc une erreur plus ou moins explicite. À partir de la version 1.2 d'ODF, plusieurs méthodes de chiffrement sont autorisées ; le fichier META-INF/manifest.xml doit indiquer laquelle a été utilisée.

## Métadonnées internes
Le format ODF permet d'embarquer des métadonnées internes dans le fichier meta.xml. Le formalisme adopte Dublin Core (préfixe « dc: ») et l'étend avec un jeu de métadonnées spécifique (préfixe « meta: »). Le format accepte également des métadonnées définies par l'utilisateur, qui suivent le formalisme RDF à partir de la version 1.2 d'ODF.

## Outils connus par la BnF

* De multiples outils d'**édition** existent, mais le formatage peut différer de l'un à l'autre (ainsi, [Microsoft signale](https://docs.microsoft.com/en-us/previous-versions/office/office-2013-resource-kit/dd797428(v=office.15)?redirectedfrom=MSDN) que « Le formatage peut être perdu lorsque les utilisateurs enregistrent et ouvrent des fichiers .odt »).
* La conversion de ou vers ODT est une opération délicate ; il arrive que certaines fonctionnalités soient perdues ou mal rendues (les marques de révision notamment sont souvent mal traitées).
* L'outil [ODF Validator](https://odftoolkit.org/conformance/ODFValidator.html), développé par [The Document Foundation](https://www.documentfoundation.org/), **valide** les fichiers ODF et dispose d'une [version en ligne](https://odfvalidator.org/). Il en existe d'autres, mais aucun ne propose une couverture complète du format.
* Un outil du même nom, [ODF Validator](https://odf.openpreservation.org/), en ligne de commande, est actuellement développé par l'[Open Preservation Foundation](https://openpreservation.org/).
* [Tika](https://tika.apache.org/) permet une extraction des métadonnées internes au format [XMP](https://www.adobe.com/products/xmp.html) et du contenu textuel.

## Usage ou présence dans les collections de la BnF
À la date du 16 mars 2021, le format ODT est peu représenté dans les collections de la BnF. Il est néanmoins susceptible de les intégrer par le biais de dons numériques natifs.