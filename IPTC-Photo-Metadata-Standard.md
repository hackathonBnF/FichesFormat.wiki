# IPTC Photo Metadata Standard
## Description
IPTC est un format de métadonnées internes adapté à tous les média mais utilisé majoritairement dans les fichiers images.
## Relations à d’autres formats
Le modèle de données a été décliné sous deux expressions distinctes ; l'une, IPTC Information Interchange Model, qui est également décrite ici, et la seconde, [XMP (Extensible Metadata Platform)](XMP).
## Sociabilité
L'expression traditionnelle du format (IIM) tend à être progressivement remplacée par l'expression [XMP](XMP).
## Versions
IPTC définit deux ensembles : [IPTC Core](https://www.iptc.org/std/photometadata/specification/IPTC-PhotoMetadata#iptc-core-schema-1-2-specifications) et [IPTC Extended](https://www.iptc.org/std/photometadata/specification/IPTC-PhotoMetadata#iptc-extension-schema-1-4-specifications).
## Documents de référence
IPTC est maintenu par l'_International Press Telecommunications Council_. Son site officiel est [https://iptc.org/standards/photo-metadata/iptc-standard/](https://iptc.org/standards/photo-metadata/iptc-standard/).

La _Federal Agencies Digitization Guidelines Initiative (FADGI)_ [détermine le sous-ensemble de métadonnées IPTC (ou XMP) exigées et optionnelles attendu dans une image issue de la numérisation](http://www.digitizationguidelines.gov/guidelines/digitize-tiff.html).

Un document non officiel de correspondance entre les éléments de métadonnées IPTC et le libellé utilisé par plusieurs logiciels est disponible sur le site [www.controlledvocabulary.com](http://www.controlledvocabulary.com/imagedatabases/iptc_core_mapped.pdf).
## Identifiants

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q776915](https://www.wikidata.org/wiki/Q776915)    |
| Just Solve the File Format Problem   |     [IPTC](http://fileformats.archiveteam.org/wiki/IPTC)    |
## Caractéristiques techniques
IPTC définit un ensemble d'éléments de métadonnées internes ; chacun d'entre eux définit pour sa valeur une longueur limitée en octets (la longueur maximale en nombre de caractères dépend donc du nome d'octets sur lesquels le codage de caractères choisi encode un caractère). IPTC définit une cardinalité (caractères obligatoire et répétable d'un élément de métadonnées) ; si l'élément peut avoir plusieurs valeurs, elles doivent être séparées par des virgules.
## Outils de visualisation et de production
Les gratuiciels [**XnView**](https://www.xnview.com/fr/) et [IrfanView](https://www.irfanview.com/) permettent de lire et d'éditer les métadonnées IPTC IIM via une interface, ainsi que l'outil [ExifTool](https://exiftool.org/) en ligne de commande.