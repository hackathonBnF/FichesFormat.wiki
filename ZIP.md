# ZIP (conteneur générique) ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description
ZIP est un format de fichier conteneur générique permettant d'empaqueter et, éventuellement, de compresser sans perte un ensemble de fichiers. Le format utilise, dans la grande majorité des cas, la méthode de compression sans perte Deflate, méthode de compression simple et générique qui agit sur la redondance des données.

## Sociabilité
L'utilisation du format ZIP est massive dans tous les secteurs. Les principaux systèmes d'exploitation gèrent désormais nativement le format.
## Relations à d’autres formats

ZIP a été utilisé comme format conteneur pour de nombreux formats spécialisés : OpenDocument Format, [EPUB](EPUB), Office Open XML - Document, etc.

## Versions
Le format, introduit en 1989, est relativement **stable** (CPO-STA). Des évolutions se sont succédées jusqu'à la version 6.3.9 (juillet 2020). On peut citer les évolutions majeures suivantes :
* version 4.5 (2001) : documentation d'une version 64 bits ;
* version 5.2 (2003) : gestion du chiffrement AES ;
* version 6.3.0 (2006) : gestion d'UTF-8 pour l'encodage des noms de fichiers.

Dans l'en-tête du fichier, on trouve deux éléments de métadonnées indiquant la version du logiciel qui a créé le fichier (_Version made by_) et celle minimale pour en réaliser l'extraction (_Version needed to extract_).
## Contenu / Conteneur
On détaille ici la nature des **contenus additionnels embarqués** (CPO-ADD) et leurs usages. La section en lien [Métadonnées internes](#Métadonnées) fournit plus de détails sur ce type de contenu précis.

Dans le cas d'un format conteneur, on précisera les formats ou les codecs embarqués des différents flux de données. Dans le cas d’un codec, on précisera dans quels conteneurs il peut être embarqué, et s’il existe un rapport particulier avec l’un d’eux.
## Organisme de maintenance et documentation de référence

Une restriction du format ZIP, basée sur la version 6.3.3, limitant la méthode de compression à Deflate et interdisant le chiffrement, est normalisée à l'ISO sous l'identifiant [ISO/IEC 21320-1](https://www.iso.org/fr/standard/60101.html). Cette norme est [diffusée gratuitement](https://standards.iso.org/ittf/PubliclyAvailableStandards/c060101_ISO_IEC_21320-1_2015.zip).

## Identifiants
On indiquera dans cette section le(s) identifiant(s) correspondant au format dans les registres de formats [_Sustainability of Digital Formats_](https://www.loc.gov/preservation/digital/formats/)  de la _Library of Congress_, [Wikidata](https://www.wikidata.org/), [PRONOM](http://www.nationalarchives.gov.uk/PRONOM/) de _The National Archives_ et le wiki [_Just Solve the File Format Problem_](http://fileformats.archiveteam.org) .

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q136218](https://www.wikidata.org/wiki/Q136218)    |
|   Bibliothèque du Congrès  |    [fdd000354](https://www.loc.gov/preservation/digital/formats/fdd/fdd000354.shtml)   |
| PRONOM        |   [fmt/](https://www.nationalarchives.gov.uk/PRONOM/fmt/)     |
| Just Solve the File Format Problem      |   [XXX](http://fileformats.archiveteam.org/wiki/)     |
## Caractéristiques techniques
**Compacité** (CPO-COM) : le format est compatible avec un nombre important de méthodes de compression, mais la méthode Deflate, sans perte, est la plus utilisée. Il est possible de n'utiliser que la fonctionnalité d'empaquetage, sans mettre en œuvre de compression. Cette option est recommandée si les données contenues ont déjà fait l'objet d'une compression. Ainsi est-il inutile de réappliquer une compression Deflate sur des fichiers [MPEG-1/2 layer 3](MP3) qui ont déjà subi une compression mieux adaptée à leur type de contenu audio. En revanche, la volumétrie d'un fichier ZIP contenant des données non compressées (par exemple, fichiers TIFF sans compression, fichiers XML, etc.) sera fortement réduite. Les outils de manipulation ZIP ont pour habitude d'indiquer par l'extension .zipx que la méthode de compression est autre que Deflate.

**Robustesse** (CPO-ROB) : le format ZIP embarque une empreinte numérique CRC-32 des fichiers contenus. Cette fonctionnalité permet d'identifier des altérations sur tout ou partie du contenu. Si une méthode de compression a été appliquée, l'empreinte correspond à la version non compressée. Il est donc nécessaire de décompresser les contenus pour contrôler l'intégrité, ce que font généralement les logiciels qui manipulent ZIP.

**Mécanismes de protection** (CPO-PRO) : la spécification définit une simple protection par mot de passe (ZipCrypto), connue pour être aisément contournable, puis, à partir de sa version 5.2, adopte la norme [AES](https://fr.wikipedia.org/wiki/Advanced_Encryption_Standard).

On notera pour mémoire le risque de sécurité introduit par des fichiers ZIP malveillants : des [bombes de décompression](https://fr.wikipedia.org/wiki/Bombe_de_d%C3%A9compression) dont la volumétrie est très réduite mais qui, une fois décompressées, occupent un espace considérable, ce qui peut geler les systèmes.

**simplicité** (CPO-SIM), **transparence** (CPO-TRA) et **indépendance / autonomie** (CPO-AUT).
## Métadonnées internes
Lorsque le format peut embarquer des métadonnées internes, qu'elles soient descriptives, de provenance ou techniques, on signalera dans cette section le type d’information et le formalisme de ces métadonnées.
## Outils connus par la BnF

Bien que l'outil WinZip ait été longtemps hégémonique, il existe désormais de multiples outils qui gèrent le format ZIP, dont des outils libres comme PeaZIP ou 7-ZIP. Un ensemble d'utilitaires pour manipuler les fichiers ZIP, [Info-ZIP](http://infozip.sourceforge.net/) est également disponible sur les principaux systèmes d'exploitation. Enfin, les langages Java (java.util.zip) et Python ([zipfile](https://docs.python.org/3/library/zipfile.html)) disposent de bibliothèques dédiées pour le traitement de ce format.

## Usage ou présence dans les collections de la BnF
Cette section décrit le ou les usage(s) majoritaire(s) du format à la BnF, et le cas échéant signale dans quels cas des fichiers de ce format ont intégré les collections de l'établissement.