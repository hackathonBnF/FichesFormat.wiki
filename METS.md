# XML-METS ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description
Le format METS a été créé en 2001 par la _Digital Library Federation_ afin de réunir dans un même fichier XML toutes les métadonnées nécessaires à la description d'un document numérisé. Depuis lors, son périmètre s'est étendu aux objets nativement numériques. 

Pensé à l'origine dans une logique d'interopérabilité, son usage comme format d'échange entre bibliothèques numériques s'avère marginal. En revanche, il est massivement utilisé par les bibliothèques et les archives comme format conteneur de métadonnées pour décrire les paquets d'informations conservés dans un système de préservation.

Enfin, il a été adopté, entre autres par Europeana et la BnF, pour encoder la mise en page détectée grâce à des méthodes d'[OLR](https://en.wikipedia.org/wiki/Document_layout_analysis).
## Sociabilité
Utilisé par la communauté des bibliothèques pour l'usage précisé ci-dessus, notamment par Europeana.
## Relations à d’autres formats
Le format METS est une spécification fondée sur le formalisme XML.

Dans son usage d'encodage de l'OLR, les spécifications d'Europeana et de la BnF ont fait le choix d'articuler METS et XML-ALTO : le fichier METS décrit dans sa carte de structure (élément <structMap>) des contenus intellectuels et fait référence à des éléments XML de l'ALTO qui décrivent des zones d'une page et donnent leur localisation dans les fichiers images.
## Versions
Une seule version majeure, des évolutions mineures successives (au 18/03/2020, version 1.12) toutes rétrocompatibles.
## Organisme de maintenance et documentation de référence
Identifiant du standard / de la norme décrivant le format ; à défaut, site officiel.
On citera ici le référentiel BnF.
## Identifiants
On indiquera dans cette section le(s) identifiant(s) correspondant au format dans les registres de formats [_Sustainability of Digital Formats_](https://www.loc.gov/preservation/digital/formats/)  de la _Library of Congress_, [Wikidata](https://www.wikidata.org/), [PRONOM](http://www.nationalarchives.gov.uk/PRONOM/) de _The National Archives_ et le wiki [_Just Solve the File Format Problem_](http://fileformats.archiveteam.org) .

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q](https://www.wikidata.org/wiki/Q)    |
|   Bibliothèque du Congrès  |    [fdd](https://www.loc.gov/preservation/digital/formats/fdd/fdd.shtml)   |
| PRONOM        |   [fmt/](https://www.nationalarchives.gov.uk/PRONOM/fmt/)     |
| Just Solve the File Format Problem      |   [XXX](http://fileformats.archiveteam.org/wiki/)     |
## Caractéristiques techniques
Codecs, encodages, compression et tous autres paramètres ayant un impact sur la durabilité des données.
## Métadonnées internes
Le format METS peut embarquer des métadonnées auto-descriptives dans son élément initial `<metsHdr>`.
## Outils
La BnF recommande l'utilisation des outils suivants pour la validation des fichiers METS :
- la caractérisation (l’extraction de métadonnées techniques ou de provenance signifiantes),
- Pour la validation : 
- Pour l'édition : un éditeur XML (la BnF utilise Oxygen XML Editor et Altova XML Spy, mais d'autres éditeurs peuvent rendre les mêmes services).

Profils, potentiellement actionnables.
## Format(s) de métadonnées de caractérisation
Comme tout format textuel, les fichiers aux formats XML-METS et XML-ALTO sont décrits techniquement par la BnF à l'aide du schéma [textMD](http://www.loc.gov/standards/textMD/).
## Usage ou présence dans les collections de la BnF
La BnF utilise le format XML-METS pour décrire la mise en page des différents contenus présents dans les pages de ses périodiques numérisés.