# Formats MUS / MUSX ![Statut](https://img.shields.io/badge/-en_cours-yellow)

_Note : les termes en **gras** sont ceux des critères de préservation mentionnés dans le document général de recommandations._

## Description

Les formats MUS (versions de Finale antérieures à 2014) et MUSX (versions postérieures à 2014) sont les formats natifs de l'application de composition musicale numérique Finale. Créé en 1987, Finale est à l'origine un logiciel développé par la société Coda Music pour Macintosh. Depuis, le logiciel a été repris par l'entreprise MakeMusic et était, jusqu'à 2024, avec son concurrent Sibelius, un des logiciels de composition et édition musicale assistées par ordinateur les plus couramment utilisés par les professionnels de la musique, compositeurs, arrangeurs et copistes. MakeMusic annonce que le support logiciel de Finale cesse à partir d'août 2024 et incite dès lors ses utilisateur·ice·s à migrer vers sa solution successeure, Dorico.

L'application Finale recouvre des usages divers : 
* Création  et composition originales réalisées par le compositeur, comme en témoignent des brouillons musicaux créés sous une forme numérique native : **capture** (esquisses musicales dont la BnF conserve des témoins exportés au format PDF : BnF, ADNUM-419) 
* Mise au net et saisie d'une oeuvre préexistante - que celle-ci ait été originellement composée sous une forme numérique ou sur un manuscrit papier - par le compositeur lui-même, ou par un copiste professionnel dans le cadre d'une prestation de "gravure musicale" : **authoring** (témoins exportés sous la forme de fichiers PDF : BnF, ADNUM-2606) 
* Génération et export de dérivés, par exemple de parties musicales séparées à partir d'une partition rassemblant l'ensemble des voix instrumentales, et de fichiers de diffusion, souvent au format PDF : **export/finalisation**

_Une présentation succincte 
* De l'**expressivité (CPS-EXP)** du format, c'est-à-dire de son usage et de ses fonctionnalités ;
* De sa position dans le cycle de production des contenus (capture, _authoring_, export/finalisation, distribution/diffusion finale) ;
* De son histoire et de son contexte de création (permettant notamment à l'institution de déterminer l'adéquation du format entre ses besoins et l'expressivité du format ;
* Ainsi que de son statut : ouvert, c'est-à-dire **documenté** (CPO-DOC) et **libre d'utilisation** (CPO-LIB), ou propriétaire.

Par opposition aux exports PDF, les fichiers .mus correspondent donc, soit aux états préparatoires d'une oeuvre originellement composée dans un environnement numérique, soit à la mise au net définitive d'une oeuvre en amont de sa diffusion et de la génération d'éventuels dérivés.
**[note de Lou : à faire vérifier auprès du Groupe formats pour les statuts capture/authoring/export...]**

Le 25 août 2024 a été annoncée par l'éditeur MakeMusic la discontinuation du produit Finale : MakeMusic encourage alors les utilisateurs de Finale à migrer sur la solution concurrente Dorico dont la licence fait momentanément l'objet d'une promotion commerciale partenaire. Cette migration doit être réalisée par le biais d'exports de données au format MusicXML, lesquels sont ensuite réinjectés par l'utilisateur dans Dorico. Suite à cette annonce, la communauté s'est mobilisée pour réaliser des tutoriels et déterminer les meilleures alternatives à Finale. 

En raison de leur nature propriétaire, l'absence de logiciels autres que Finale pour restituer leur contenu, la fin de la maintenance de ce dernier logiciel et leur manque de transparence (jusqu'à 2014), la BnF recommande la migration urgente de ces fichiers vers le format MusicXML à l'aide de la dernière version du logiciel Finale.

## Qualité et caractéristiques du flux
**Dans le cas d'un format de flux ou « codec »**, mentionner ici les caractéristiques minimales et maximales de qualité permises par le format (profondeur et fréquence d'échantillonnage, nombre de canaux, etc.).
## Sociabilité
Une évaluation du niveau d’adoption du format (CPO-SOC), de sa(ses) **communauté(s) d'utilisateurs** et du niveau de support logiciel et matériel (CPO-OUT).
## Relations à d’autres formats

Format MIDI (voir https://moddingwiki.shikadi.net/wiki/MUS_Format) pour le format `.mus`.

Format ZIP pour le format `.musx`.

Formats musicxml et MXL (compressé) - dans un conteneur ZIP.

Format ETF (Enigma Transportable File) - pour le partage entre les OS Windows et Mac - qui au lieu d'être binaire était un format textuel.

Format Finale Performance Assessment (`.fpa`), déprécié en 2007.

Format PDF (pour les versions de diffusion largement utilisées par les compositeurs)

## Versions
Versions 1, 2 et 3.

La(les) dernière(s) version(s) de Finale ne peuvent convertir vers MusicXML que les fichiers .mus (à partir de la version 3.5) et non les fichiers produits par les premières versions de Finale pour Macintosh.

## Contenu (pour un format conteneur) / Conteneur (pour un format de flux ou « codec »)
**Pour un format conteneur**, on détaille ici la nature des **contenus additionnels embarqués** (CPO-ADD) et leurs usages. La section en lien [Métadonnées internes](#Métadonnées) fournit plus de détails sur ce type de contenu précis. On précise les formats ou « codecs » embarqués des différents flux de données.

**Dans le cas d’un format de flux (ou « codec »)**, on précisera dans quels conteneurs il peut être embarqué, et s’il existe un rapport particulier avec l’un d’eux.
## Organisme de maintenance et documentation de référence
Les formats MUS(X) sont propriétaires et leurs spécifications ne sont pas publiées. De ce fait, le niveau d'information disponible sur ces formats est jugé très insuffisant [par la Bibliothèque du Congrès](https://www.loc.gov/preservation/digital/formats/fdd/fdd000632.shtml) (**CPO-DOC**).

* Site officiel de MakeMusic : https://www.finalemusic.com/

On trouve quelques informations sur la structure du format sur [un wiki dédié aux jeux DOS](https://moddingwiki.shikadi.net/wiki/MUS_Format).
Chaque ressource web doit avoir été collectée par Internet Archive ; la référence doit mentionner à la fois la ressource dans cet entrepôt et l'URL actuelle de la ressource. Ex. : 
* Spécification du DSF : _DSF File Format Specification_, Sony, v. 1.01 [URL actuelle](https://dsd-guide.com/sites/default/files/white-papers/DSFFileFormatSpec_E.pdf), [version archivée](https://web.archive.org/web/20220623042026/https://dsd-guide.com/sites/default/files/white-papers/DSFFileFormatSpec_E.pdf).

Dans le cas où l'URL n'a pas été collectée par IA, se rendre sur [le site](https://web.archive.org/) et demander la collecte en entrant l'URL dans la fenêtre de texte en bas à droite, intitulée "Save page now".
## Identifiants

Extension(s) : `.mus` et `.musx`. Avant la version 3.5, première version de Finale pour Windows, les fichiers produits par le logiciel sur Macintosh n'avaient pas d'extension.

Type(s) MIME : le type MIME non officiel est `application/vnd.makemusic.notation`. _Est-ce applicable à .mus et .musx ?_

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q105863379](https://www.wikidata.org/wiki/Q105863379) (`.mus`)<br/>[Q125947385](https://www.wikidata.org/wiki/Q125947385) (`.musx`)    |
|   Bibliothèque du Congrès  |    [fdd000632](https://www.loc.gov/preservation/digital/formats/fdd/fdd000632.shtml) (`.mus`)<br/>[fdd000631](https://www.loc.gov/preservation/digital/formats/fdd/fdd000631.shtml) (`.musx`)   |
| PRONOM        |   [fmt/1971](https://www.nationalarchives.gov.uk/PRONOM/fmt/1971) (`.mus`, v. 1)<br/>[fmt/1972](https://www.nationalarchives.gov.uk/PRONOM/fmt/1972) (`.mus`, v. 2)<br/>[fmt/397](https://www.nationalarchives.gov.uk/PRONOM/fmt/397) (`.mus`, v. 3 et supérieures)<br/>[fmt/1974](https://www.nationalarchives.gov.uk/PRONOM/fmt/1974) (`.musx`)    |
| Just Solve the File Format Problem      |   [Finale](http://fileformats.archiveteam.org/wiki/Finale)     |

On notera que le registre PRONOM nomme ces fichiers « Enigma Binary File » en raison de leur signature numérique, acronyme qui signifie _Environment for Notation Intuitive Graphic Music Algorithms_.

## Caractéristiques techniques
On décrira ici les caractéristiques techniques ayant un impact sur la durabilité des données, en particulier sur les critères de **compacité** (CPO-COM, notamment le ou les algorithme(s) de compression disponibles), **simplicité** (CPO-SIM), **mécanismes de protection** (CPO-PRO), **robustesse** (CPO-ROB), **transparence** (CPO-TRA) et **indépendance / autonomie** (CPO-AUT).
## Métadonnées internes
Lorsque le format peut embarquer des métadonnées internes, qu'elles soient descriptives, de provenance ou techniques, on signalera dans cette section le type d’information et le formalisme de ces métadonnées.
## Outils connus par la BnF

Seul l'outil Finale permet de lire, d'éditer et de convertir les fichiers MUS(X). En 2024, la BnF est propriétaire d'une licence (abonnement ou acquisition ??**[Note de Lou : X. A. ne m'a jamais répondu mais, après avoir échangé avec Louise, je pense que c'est une acquisition]** Finale v. 26.3 permettant des exports MusicXML v.3.1. Il est à noter que les versions ultérieures de Finale (v.27) permettent des exports en Music XML v.4, dernière version du format MusicXML à la date de rédaction de ces lignes (2024-10-24), et qu'il est donc préférable d'utiliser cette dernière version afin de migrer les fichiers MUS(X) vers MusicXML.

On mentionnera  si l'une des versions de l'outil est préférable à une autre.
## Usage ou présence dans les collections de la BnF
Cette section décrit le ou les usage(s) majoritaire(s) du format à la BnF, et signale dans quels cas des fichiers de ce format ont intégré les collections de l'établissement.

Le département de la Musique de la BnF a reçu dans le cadre de plusieurs dons d'archives de compositeurs des fichiers .mus. Ces saisies numériques sont identifiées par le département de la Musique soit comme des tapuscrits numériques originaux; soit comme des épreuves éditoriales. 

Comme précisé plus haut, à côté (et parfois à la place) de ces fichiers .mus peuvent être donnés par les donateurs des exports .pdf de ces saisies, lesquels sont utilisés par les compositeurs en tant que versions de diffusion auprès de leurs clients et collaborateurs. Le département de la Musique a également pu encourager le versement par les donateurs de ces seuls exports .pdf, en lieu et place des fichiers .mus, le format PDF étant alors, à l'inverse du format MUS, un format maitrisé de la Politique de formats de la BnF et de ce fait, considéré par le département de la Musique comme un format "préféré". Ces exports PDF présentent l'intérêt d'être aisément exploitables en tant qu’artefacts de diffusion dans les interfaces de consultation et outils de la BnF, tout en étant issus du producteur du fonds et de ce fait considérés comme des archives authentiques de par cette provenance (Fonds Michael Galasso). 

Suite à l'annonce de la discontinuation de Finale, le département de la Musique, confronté à des fonds numériques recelant uniquement des fichiers .mus, sans exports PDF "authentiques" issus du producteur du fonds, a mené un chantier d'exports afin de générer lui-même des artefacts de diffusion. Compte tenu des scories représentées dans certains exports PDF, le département de la Musique et le Groupe format de la BnF, ont privilégié des exports en PNG 600 dpi (Fonds François Leclère). 
