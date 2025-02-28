# PDF ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description
Le format PDF a été développé par la société Adobe pour présenter une combinaison d'éléments graphiques, textuels, et interactifs dans une mise en page constante quel que soit l'environnement de consultation. Il a été développé par Adobe au début des années 1990 et présenté à la conférence dédiée aux systèmes d'exploitation Windows et OS/2 en janvier 1993. Il s'agit d'un format propriétaire mais Adobe a publié ses spécifications sous forme de plusieurs normes ISO à partir de 2008 (**CPO-DOC**). Bien qu'Adobe ait déposé des brevets logiciels sur le format (**CPO-LIB**), il promeut son utilisation en ne demandant pas de redevance aux applications qui lisent et produisent des fichiers PDF. C'est un format omniprésent mais également très complexe en raison de la multiplicité des contenus qu'il peut embarquer.

Une présentation succincte de l'histoire et de l’usage du format, ainsi que de son statut : ouvert, c'est-à-dire **documenté** (CPO-DOC) et **libre d'utilisation** (CPO-LIB), ou propriétaire. On y détaille également d'éventuels intitulés alternatifs sous lesquels est connu le format.
## Sociabilité
Une évaluation du niveau d’adoption du format (CPO-SOC), de sa(ses) **communauté(s) d'utilisateurs** et du niveau de support logiciel et matériel (CPO-OUT).
## Relations à d’autres formats

Lien avec langage Postscript ?

## Versions

* [PDF/A](PDF A)
* PDF/E
* PDF/X
* PDF/VT
* PDF/UA

Les variantes / restrictions du format PDF pour des usages spécifiques sont très nombreuses. On en trouvera une description concise sur [cette page](https://pdfa.org/pdf-standards-explained-with-a-focus-on-the-newest/).

_S’il a différentes versions successives ayant un impact significatif sur la durabilité des données. On évoquera ici le niveau de **stabilité** (CPO-STA) du format. Si le format définit des profils spécifiques (par exemple, "High profile" pour H.264), en particulier s'ils permettent de déduire l'usage prévu du contenu par le créateur, on les détaillera ici._

## Contenu

PDF est un format textuel (sauf pour quelques parties binaires). Pour en savoir plus, voir [la présentation d'Ange Albertini sur l'anatomie d'un PDF](https://speakerdeck.com/ange/lets-write-a-pdf-file?slide=4).

### Texte

Le format PDF peut embarquer du texte, mais il est présent sous forme de glyphes (éléments typographiques) localisés sur la page par des coordonnées. Cette caractéristique rend souvent problématique l'extraction de texte depuis un PDF. Pour plus de détails, voir le billet de blog « What's so hard about PDF text extraction? », accessible sur https://web.archive.org/web/20230107081641/https://filingdb.com/b/pdf-text-extraction.

### Polices
Le PDF peut embarquer en totalité ou partiellement les polices de caractères utilisées dans les éléments textuels. Afin de garantir une restitution fidèle, il est recommandé d'embarquer les polices : si la police choisie n'est pas embarquée et n'est pas disponible sur la machine du lecteur, elle sera remplacée par une police de substitution, ce qui pourra affecter sensiblement la mise en page.

Dans le cas où la présence des polices dans le fichier fait craindre une récupération de ces polices, il est possible d'embarquer uniquement le sous-ensemble des caractères effectivement utilisés dans les éléments textuels, ou bien même de vectoriser le texte.

### Images
Les images embarquées dans un PDF peuvent être encodées selon différents algorithmes de compression :
* Réversibles, adaptés aux images binarisées : CCITT Groupe 4, JBIG2 ;
* Réversibles, adaptés à tout type de données : Deflate (ZIP), LZW, RLE ;
* Avec pertes : JPEG ;
* Avec ou sans pertes : JPEG 2000.

Chaque image, décrite comme un `object` dans le PDF, dispose d'un attribut `Filter` qui indique le type de compression ; sa valeur est respectivement : « CCITTFaxDecode », « JBIG2Decode », « FlateDecode », « LZWDecode », « RunLengthDecode », « DCTDecode », « JPXDecode ».

### Signature

Le format PDF gère des mécanismes de **signature numérique (CPO-PRO)**. _à détailler_

### Autres contenus

Le PDF peut contenir un très grand nombre de contenus :
* Zones de formulaire ;
* Hyperliens ;
* Vidéos ;
* Commentaires ;
* Boutons et éléments interactifs en Javascript.

Certaines de ces fonctionnalités (les formulaires, par exemple) ne sont gérées correctement que par Adobe Reader.

Les PDF de type « portfolio » sont des conteneurs arbitraires embarquant toutes sortes de fichiers, mais même dans le cas d'un PDF « standard », il est possible d'embarquer des flux de toute nature dans des _objects_ contenant des flux (_stream_).

## Organisme de maintenance et documentation de référence
_Cette section donne l'identifiant du standard / de la norme décrivant le format ou à défaut son site officiel, ainsi que, le cas échéant, de la documentation additionnelle ou des études exhaustives sur le format dans une perspective de préservation à long terme._

Le format PDF est maintenu par la [PDF Association](https://pdfa.org/), groupement d'organisations parmi lesquelles, Adobe, créatrice du format, occupe une place importante. Il est également normalisé à l'ISO sous l'identifiant [ISO 32000](https://www.iso.org/fr/search.html?q=32000).

Johann van der Knijff (Bibliothèque royale des Pays-Bas) réunit sur son blog Bitsgalore une documentation conséquente sur les risques de préservation posés par le format PDF. On se référera utilement à [son billet sur l'identification de risques à l'aide des outils JHOVE et veraPDF]().

## Identifiants

Extension(s) : `.pdf`.

Type(s) MIME : `application/pdf`.

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q42332](https://www.wikidata.org/wiki/Q42332) et un item par version du format    |
|   Bibliothèque du Congrès  |    [fdd000030](https://www.loc.gov/preservation/digital/formats/fdd/fdd000030.shtml) et de nombreux autres pour les versions et variantes du format   |
| PRONOM        |   Un identifiant par variante et version du format, voir [ce tableau](http://fileformats.archiveteam.org/wiki/PDF#Identifiers)     |
| Just Solve the File Format Problem      |   [PDF](http://fileformats.archiveteam.org/wiki/PDF)     |
## Caractéristiques techniques
_On décrira ici les caractéristiques techniques ayant un impact sur la durabilité des données, en particulier sur les critères de **compacité** (CPO-COM, notamment le ou les algorithme(s) de compression disponibles), **simplicité** (CPO-SIM), **mécanismes de protection** (CPO-PRO), **robustesse** (CPO-ROB), **transparence** (CPO-TRA) et **indépendance / autonomie** (CPO-AUT)._

### Taille de la page
La taille d'une page d'un PDF se trouve dans un _object_ de type _MediaBox_, en nombre de points (le point étant par défaut 1/72e de pouce ; ainsi, une page A4 dans une résolution de 72 ppp aura souvent pour valeurs 0 0 595 842). Il est possible de spécifier en supplément une taille plus réduite dans un _object_ de type _CropBox_. C'est cette portion, plus réduite, qui sera affichée par un lecteur, les parties marginales restant invisibles. (Cette fonctionnalité permet notamment, pour les PDF à imprimer, de placer des chartes couleur CMJN qui ne seront donc pas visibles dans le produit final.)

### Modifications incrémentales
Lorsqu'un PDF a été édité, il est parfois possible de revenir à son état précédent à condition que la modification ait été enregistrée sous forme de modification incrémentale (_incremental update_). L'outil Apache Tika, utilisé avec l'option `-z` peut extraire du PDF la version antérieure, tout comme l'outil [PDFResurrect](https://github.com/enferex/pdfresurrect). Manuellement, il est également possible d'identifier une modification incrémentale en ouvrant le PDF avec un éditeur de texte et en comptant le nombre de marqueurs de fin de fichier (`%%EOF`). Supprimer ce qui suit dans un éditeur hexadécimal permet de restaurer la précédente version du PDF.

### Sécurité et chiffrement

L'ouverture d'un PDF peut être protégée par mot de passe, par la définition d'un mot de passe de type _user_. Cette protection restreint l'ouverture et la consultation du contenu du fichier ; la protection est variable, de très faible (RC4 40 bits) à très solide (AES-256). Dans ce cas, les outils d'analyse (Apache Tika, JHOVE, veraPDF, etc.) échouent également à analyser le contenu du PDF et renvoient une erreur plus ou moins explicite.

En complément, le format PDF définit un certain nombre d'autorisations protégeant l'impression à basse ou haute définition, l'extraction de contenu pour des besoins d'accessibilité ou non, l'assemblage, le commentaire, le remplissage de formulaire et toute autre modification. La protection des PDF passe par un chiffrement du texte et des flux (_stream objects_) du PDF et la définition d'un mot de passe de type _owner_/_creator_. Il est possible de connaître les actions interdites sur le fichier grâce à la commande `qpdf --show-encryption`. Un tel chiffrement, contrairement à celui qui conditionne l'ouverture du PDF à l'entrée d'un mot de passe, est souvent aisé à supprimer grâce à la commande `qpdf --decrypt`. Par ailleurs, ces autorisations ne sont qu'indicatives et le choix de les respecter ou non repose sur les logiciels de lecture et édition de PDF.

### Linéarisation

Les PDF peuvent être « linéarisés » (_linearized_) afin d'optimiser leur transfert par réseau. Un PDF linéarisé peut ainsi être affiché progressivement à l'utilisateur·ice sans attendre son téléchargement complet.

## Métadonnées internes
Le format PDF peut embarquer des métadonnées internes au format XMP.

Une [liste de propriétés signifiantes des fichiers PDF](https://docs.google.com/spreadsheets/d/1eW7R8yACBciNimr16Z2ptC7fs1FlmZMnzdtG_DHBuD4/edit#gid=0) a été proposée par Tyler Thorsted.

## Outils connus par la BnF
_On citera dans cette section les outils que la BnF considère comme particulièrement utiles pour réaliser :
- la caractérisation ;
- la validation du format ;
- et, le cas échéant, la production ou la migration.

On mentionnera  si l'une des versions de l'outil est préférable à une autre._

[Un billet du blog Bitsgalore](https://www.bitsgalore.org/2021/09/06/pdf-processing-and-analysis-with-open-source-tools) précédemment cité réunit une liste très complète d'outils pour travailler avec le format PDF.

Il existe de nombreux logiciels de lecture, mais, bien que tous tentent de restituer des documents mal formés, leur tolérance à l'erreur est variable. Un PDF peut donc être illisible avec un lecteur et s'afficher avec un autre. Adobe Reader est le plus complet ; bien qu'il soit distribué gratuitement, il n'est pas libre.

L'outil mupdf dispose d'utilitaires utiles pour obtenir des informations sur le PDF, y compris sur ses problèmes de structure (`mutool info <nom_de_fichier>`), recalculer les _offsets_ des objets composant le PDF et leur longueur (`mutool clean <nom_de_fichier>`) et décompresser les flux binaires si l'on souhaite explorer le PDF (`mutool clean -d <nom_de_fichier>`).

[Apache PDFBox](https://pdfbox.apache.org/) dispose d'une commande `debug` qui permet d'inspecter la structure du PDF et ses objets en en donnant une représentation visuelle parallèle.

L'outil de lecture [Sumatra](https://www.sumatrapdfreader.org/free-pdf-reader), disponible exclusivement sur Windows, a l'avantage d'actualiser le PDF en temps réel lorsque le fichier est modifié dans un éditeur en parallèle.

**Attention à ne pas enregistrer un PDF ouvert dans un éditeur de texte : cela modifie généralement les espaces et corrompt la table des offset de chaque `object`.**
## Usage ou présence dans les collections de la BnF
Cette section décrit le ou les usage(s) majoritaire(s) du format à la BnF, et signale dans quels cas des fichiers de ce format ont intégré les collections de l'établissement.