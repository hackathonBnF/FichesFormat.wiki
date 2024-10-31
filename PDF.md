# PDF ![Statut](https://img.shields.io/badge/-en_cours-yellow)

_De l'info intéressante à exploiter ici : https://www.dpconline.org/events/past-events/preserving-documents-forever-when-is-a-pdf-not-a-pdf_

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

PDF est un format textuel (sauf pour quelques parties binaires). Pour en savoir plus, voir [la présentation d'Ange Albertini sur l'anatomie d'un PDF](https://speakerdeck.com/ange/lets-write-a-pdf-file?slide=4).
### Polices
Le PDF peut embarquer en totalité ou partiellement les polices de caractères utilisées dans les éléments textuels. Afin de garantir une restitution fidèle, il est recommandé d'embarquer les polices : si la police choisie n'est pas embarquée et n'est pas disponible sur la machine du lecteur, elle sera remplacée par une police de substitution, ce qui pourra affecter sensiblement la mise en page.

Dans le cas où la présence des polices dans le fichier fait craindre une récupération de ces polices, il est possible d'embarquer uniquement le sous-ensemble des caractères effectivement utilisés dans les éléments textuels, ou bien même de vectoriser le texte.

### Images
Les images embarquées dans un PDF peuvent être encodées selon différents algorithmes de compression :
* Réversibles, adaptés aux images binarisées : CCITT Groupe 4, JBIG2 ;
* Réversibles, adaptés à tout type de données : Deflate, LZW, RLE ;
* Avec pertes : JPEG ;
* Avec ou sans pertes : JPEG 2000.

Chaque image, décrite comme un `object` dans le PDF, dispose d'un attribut `Filter` dont les valeurs seront respectivement : « CCITTFaxDecode », « JBIG2Decode », « FlateDecode », « LZWDecode », « RunLengthDecode », « DCTDecode », « JPXDecode ».

## Organisme de maintenance et documentation de référence
_Cette section donne l'identifiant du standard / de la norme décrivant le format ou à défaut son site officiel, ainsi que, le cas échéant, de la documentation additionnelle ou des études exhaustives sur le format dans une perspective de préservation à long terme._

Johann van der Knijff (Bibliothèque royale des Pays-Bas) réunit sur son blog Bitsgalore une documentation conséquente sur les risques de préservation posés par le format PDF. On se référera utilement à [son billet sur l'identification de risques à l'aide des outils JHOVE et veraPDF]().

Une [liste de propriétés signifiantes des fichiers PDF](https://docs.google.com/spreadsheets/d/1eW7R8yACBciNimr16Z2ptC7fs1FlmZMnzdtG_DHBuD4/edit#gid=0) a été proposée par Tyler Thorsted.
## Identifiants
On indiquera dans cette section le(s) identifiant(s) correspondant au format dans les registres de formats [_Sustainability of Digital Formats_](https://www.loc.gov/preservation/digital/formats/)  de la Bibliothèque du Congrès, [Wikidata](https://www.wikidata.org/), [PRONOM](http://www.nationalarchives.gov.uk/PRONOM/) de _The National Archives_ et le wiki [_Just Solve the File Format Problem_](http://fileformats.archiveteam.org).

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q](https://www.wikidata.org/wiki/Q)    |
|   Bibliothèque du Congrès  |    [fdd](https://www.loc.gov/preservation/digital/formats/fdd/fdd.shtml)   |
| PRONOM        |   [fmt/](https://www.nationalarchives.gov.uk/PRONOM/fmt/)     |
| Just Solve the File Format Problem      |   [XXX](http://fileformats.archiveteam.org/wiki/)     |
## Caractéristiques techniques
_On décrira ici les caractéristiques techniques ayant un impact sur la durabilité des données, en particulier sur les critères de **compacité** (CPO-COM, notamment le ou les algorithme(s) de compression disponibles), **simplicité** (CPO-SIM), **mécanismes de protection** (CPO-PRO), **robustesse** (CPO-ROB), **transparence** (CPO-TRA) et **indépendance / autonomie** (CPO-AUT)._

### Modifications incrémentales
Lorsqu'un PDF a été édité, il est parfois possible de revenir à son état précédent à condition que la modification ait été enregistrée sous forme de modification incrémentale (_incremental update_). L'outil Apache Tika, utilisé avec l'option `-z` peut extraire du PDF la version antérieure, tout comme l'outil [PDFResurrect](https://github.com/enferex/pdfresurrect).
## Métadonnées internes
Lorsque le format peut embarquer des métadonnées internes, qu'elles soient descriptives, de provenance ou techniques, on signalera dans cette section le type d’information et le formalisme de ces métadonnées.
## Outils connus par la BnF
_On citera dans cette section les outils que la BnF considère comme particulièrement utiles pour réaliser :
- la caractérisation ;
- la validation du format ;
- et, le cas échéant, la production ou la migration.

On mentionnera  si l'une des versions de l'outil est préférable à une autre._

[Un billet du blog Bitsgalore](https://www.bitsgalore.org/2021/09/06/pdf-processing-and-analysis-with-open-source-tools) précédemment cité réunit une liste très complète d'outils pour travailler avec le format PDF.

L'outil mupdf dispose d'utilitaires bien utiles pour obtenir des informations sur le PDF, y compris sur ses problèmes de structure (`mutool info <nom_de_fichier>`), recalculer les _offsets_ des objets composant le PDF et leur longueur (`mutool clean <nom_de_fichier>`) et décompresser les flux binaires si l'on souhaite explorer le PDF (`mutool clean -d <nom_de_fichier>`).
## Usage ou présence dans les collections de la BnF
Cette section décrit le ou les usage(s) majoritaire(s) du format à la BnF, et signale dans quels cas des fichiers de ce format ont intégré les collections de l'établissement.