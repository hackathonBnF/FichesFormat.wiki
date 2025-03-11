# Formats MUS / MUSX ![Statut](https://img.shields.io/badge/-à_valider-blue)

## Description

Les formats MUS (versions de Finale antérieures à 2014, également nommé « Enigma Binary File ») et MUSX (versions postérieures à 2014) sont les formats natifs de l'application de composition musicale numérique Finale. Créé en 1987, Finale est à l'origine un logiciel développé par la société Coda Music pour Macintosh. Depuis, le logiciel a été repris par l'entreprise MakeMusic et était, jusqu'à 2024, avec son concurrent Sibelius, un des logiciels de composition et édition musicale assistées par ordinateur les plus couramment utilisés par les professionnels de la musique, compositeurs, arrangeurs et copistes. MakeMusic annonce que le support logiciel de Finale cesse à partir d'août 2024 et incite dès lors ses utilisateur·ice·s à migrer vers sa solution successeure, Dorico.

Les formats MUS et MUSX sont utilisés lors de deux étapes du cycle de production des compositions musicales :
* Création et composition originales nativement numériques réalisées par le compositeur (étape de création) ;
* Mise au net et saisie d'une œuvre préexistante - que celle-ci ait été originellement composée sous une forme numérique ou sur un manuscrit papier - par le compositeur lui-même, ou par un copiste professionnel dans le cadre d'une prestation de « gravure musicale » (étape de finalisation).

Après quoi, la génération et l'export de dérivés (étape de diffusion), par exemple de parties musicales séparées à partir d'une partition rassemblant l'ensemble des voix instrumentales, et de fichiers de diffusion, est réalisée dans d'autres formats (PDF, le plus souvent).

Les formats MUS et MUSX sont des formats de composition musicale très répandus et ne peuvent donc être refusés par la BnF, au risque de perdre des documents de grande valeur artistique et historique. Néanmoins, en raison de leur nature propriétaire, de l'absence de logiciels autres que Finale pour restituer leur contenu, de la fin de la maintenance de ce dernier logiciel et de leur manque de transparence (jusqu'à 2014), la BnF recommande la migration urgente de ces fichiers vers le format [MusicXML](https://www.w3.org/2021/06/musicxml40/) à l'aide de la dernière version du logiciel Finale en supplément des données originales au format MUS(X).

## Sociabilité

Jusqu'à l'annonce de son remplacement par Dorico en 2024, Finale était l'un des trois logiciels de composition musicale les plus couramment utilisés par les compositeur·ice·s.

Aucune institution ayant répondu à l'enquête de l'_Open Preservation Foundation_ sur les politiques de formats ne les identifie comme des formats préférés ou acceptés, mais la Bibliothèque du Congrès indique qu'elle possède plusieurs milliers de ces fichiers dans ses collections

## Relations à d’autres formats

Les formats décrits par cette fiche ne doivent pas être confondus avec [plusieurs formats portant également l'extension `.mus`](https://www.vgmpf.com/Wiki/index.php?title=MUS), proches du format MIDI et utilisés dans le secteur du jeu vidéo.

Le format `.musx` est une spécialisation du format [ZIP](ZIP).

Le 25 août 2024 a été annoncée par l'éditeur MakeMusic la fin de maintenance du produit Finale : MakeMusic encourage alors les utilisateurs de Finale à migrer sur la solution concurrente Dorico dont la licence fait momentanément l'objet d'une promotion commerciale partenaire. Cette migration doit être réalisée par le biais d'exports de données au format [MusicXML](https://www.w3.org/2021/06/musicxml40/), lesquels sont ensuite réimportés par l'utilisateur·ice dans Dorico.

Le format Enigma Transportable File est un format d'export ayant une structure textuel permettant à l'origine l'interopérabilité entre projets produits par les versions Mac et Windows du logiciel. Le format Finale Performance Assessment (`.fpa`) a également été un format d'export de Finale dans une perspective de diffusion sur le web. Ces deux formats ont été dépréciés en 2007.

## Versions

Plusieurs versions successives du format MUS, liées aux versions du logiciel, existent. Le registre PRONOM distingue en effet les versions 1, 2 et 3 et suivantes. A partir de la version 3.5, le logiciel dispose d'une version pour le système d'exploitation Windows. De ce fait, les dernières versions de Finale ne peuvent convertir vers MusicXML que les fichiers .mus (à partir de la version 3.5) et non les fichiers produits par les premières versions de Finale pour Macintosh.

## Organisme de maintenance et documentation de référence

Les formats MUS(X) sont propriétaires et leurs spécifications ne sont pas publiées. De ce fait, le niveau d'information disponible sur ces formats est jugé très insuffisant [par la Bibliothèque du Congrès](https://www.loc.gov/preservation/digital/formats/fdd/fdd000632.shtml) (**CPO-DOC**).

Le site officiel de Finale est https://www.finalemusic.com/

## Identifiants

Extension(s) : `.mus` et `.musx`, mais aussi `.ftmx` pour les fichiers de modèles (_template_). Avant la version 3.5, première version de Finale pour Windows, les fichiers produits par le logiciel sur Macintosh n'avaient pas d'extension.

Type(s) MIME : le type MIME (non officiel) est `application/vnd.makemusic.notation`.

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q105863379](https://www.wikidata.org/wiki/Q105863379) (`.mus`)<br/>[Q125947385](https://www.wikidata.org/wiki/Q125947385) (`.musx`)    |
|   Bibliothèque du Congrès  |    [fdd000632](https://www.loc.gov/preservation/digital/formats/fdd/fdd000632.shtml) (`.mus`)<br/>[fdd000631](https://www.loc.gov/preservation/digital/formats/fdd/fdd000631.shtml) (`.musx`)   |
| PRONOM        |   [fmt/1971](https://www.nationalarchives.gov.uk/PRONOM/fmt/1971) (`.mus`, v. 1)<br/>[fmt/1972](https://www.nationalarchives.gov.uk/PRONOM/fmt/1972) (`.mus`, v. 2)<br/>[fmt/397](https://www.nationalarchives.gov.uk/PRONOM/fmt/397) (`.mus`, v. 3 et supérieures)<br/>[fmt/1974](https://www.nationalarchives.gov.uk/PRONOM/fmt/1974) (`.musx`)    |
| Just Solve the File Format Problem      |   [Finale](http://fileformats.archiveteam.org/wiki/Finale)     |

On notera que le registre PRONOM nomme ces fichiers « Enigma Binary File » en raison de leur signature numérique, acronyme qui signifie _Environment for Notation Intuitive Graphic Music Algorithms_.

## Caractéristiques techniques

Les fichiers MUS et MUSX sont généralement peu volumineux en raison de la nature de leur contenu mais également de la structure binaire des fichiers MUS et de la compression _Deflate_ appliquée aux fichiers MUSX (**CPO-COM**).

La robustesse (**CPO-ROB**) et la transparence (**CPO-TRA**) du format MUSX tiennent de sa structure fondée sur ZIP et XML.

Aucun risque lié à une éventuelle dépendance n'a été identifié pour ces formats (**CPO-AUT**).

## Métadonnées internes

Le format MUSX dispose à sa racine d'un fichier `NotationMetadata.xml` qui peut embarquer de nombreuses métadonnées descriptives (titre, compositeur·ice, date et application de création et de modification, etc.).

## Outils connus par la BnF

* **Lecture et transformation** : Du fait qu'il est l'outil propriétaire de création des fichiers MUS/MUSX, Finale est le principal outil de lecture, édition et transformation des fichiers MUS(X). Les dernières versions de Finale (v.27) permettent des exports en MusicXML v.4, dernière version du format MusicXML ; il est donc préférable d'utiliser cette dernière version afin de migrer les fichiers MUS(X) vers MusicXML. Néanmoins, il existe d'autres outils qui importent ou exportent des fichiers MUS/MUSX selon [cette page](http://www.music-notation.info/en/formats/FinaleFormat.html) ; aucun n'ayant été testé par la BnF, celle-ci ne peut en mesurer le niveau réel de support des formats en question.

## Usage ou présence dans les collections de la BnF

Le département de la Musique de la BnF a reçu dans le cadre de plusieurs dons d'archives de compositeurs des fichiers MUS. Ces collections numériques sont identifiées par le département de la Musique soit comme des tapuscrits numériques originaux, soit comme des épreuves éditoriales. 

Comme précisé plus haut, à côté (et parfois à la place) de ces fichiers .mus peuvent être donnés par les donateurs des exports PDF de ces saisies, lesquels sont utilisés par les compositeurs en tant que versions de diffusion auprès de leurs clients et collaborateurs. Le département de la Musique a également pu encourager le versement par les donateurs de ces seuls exports PDF, en lieu et place des fichiers MUS, le format PDF étant alors, à l'inverse du format MUS, un format maitrisé de la Politique de formats de la BnF et de ce fait, considéré par le département de la Musique comme un format « préféré ». Ces exports PDF présentent l'intérêt d'être aisément exploitables en tant qu’artefacts de diffusion dans les interfaces de consultation et outils de la BnF, tout en étant issus du producteur du fonds et de ce fait considérés comme des archives authentiques de par cette provenance (Fonds Michael Galasso). 

Suite à l'annonce de la fin de maintenance de Finale, le département de la Musique, confronté à des fonds numériques recelant uniquement des fichiers MUS, sans export PDF « authentique » issu du producteur du fonds, a mené un chantier d'exports afin de générer lui-même des artefacts de diffusion. Compte tenu des scories représentées dans certains exports PDF, le département de la Musique et le Groupe format de la BnF ont privilégié des exports en PNG 600 dpi (Fonds François Leclère). 
