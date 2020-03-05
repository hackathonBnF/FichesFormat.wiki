# JPEG 2000 BnF ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description
Cette entrée décrit le standard d’encodage et de compression d’images JPEG 2000 ainsi que son format conteneur dans son profil d’application BnF.

L’encodage JPEG 2000 supporte une compression par ondelettes sélective (les zones identifiées comme moins riches en information seront davantage compressées).
## Sociabilité
Bien que les appareils photographiques ne puissent produire des images JP2, et que les navigateurs ne gèrent pas nativement ce format, les institutions patrimoniales sont nombreuses à l’avoir choisi (BnF, _Library of Congress_, _Wellcome Library_, _British Library_, etc.). En outre, sa variante pour l’image animée, Motion JPEG 2000, a été plus largement adoptée et est souvent proposée par les caméras numériques comme format de sortie. 
## Relations à d’autres formats
Si le format est une extension, une restriction ou s’inspire simplement d’un autre format.
## Versions
S’il a différentes versions ayant un impact significatif sur la durabilité des données.
## Contenu
Le format conteneur JP2 peut embarquer des flux complémentaires au flux image JPEG 2000 (transparence, informations sur le profil couleur et autres métadonnées).
## Organisme de maintenance et documentation de référence
Le format JPEG 2000 est maintenu par le groupe de travail international _Joint Photographic Experts Group_. Il a fait l'objet de la norme ISO/IEC 15444-1.
## Identifiants
On indiquera dans cette section le(s) identifiant(s) correspondant au format dans les registres de formats [_Sustainability of Digital Formats_](https://www.loc.gov/preservation/digital/formats/)  de la _Library of Congress_, [Wikidata](https://www.wikidata.org/), [PRONOM](http://www.nationalarchives.gov.uk/PRONOM/) de _The National Archives_ et le wiki [_Just Solve the File Format Problem_](http://fileformats.archiveteam.org) .

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q](https://www.wikidata.org/wiki/Q)    |
|   Bibliothèque du Congrès  |    [fdd](https://www.loc.gov/preservation/digital/formats/fdd/fdd.shtml)   |
| PRONOM        |   [fmt/](https://www.nationalarchives.gov.uk/PRONOM/fmt/)     |
| Just Solve the File Format Problem      |   [XXX](http://fileformats.archiveteam.org/wiki/)     |
## Caractéristiques techniques
Deux types de compression existent (« _lossless_ » : RCT pour _Reversible Component Transfer_ / « _lossy_ » : ICT pour _Irreversible Component Transfer_), avec plusieurs niveaux de compression différents. La conversion sans perte garantit une réduction conséquente du poids des données tout en restant réversible. La conversion avec perte est plus efficace que la compression JPEG ; le choix du taux de compression est néanmoins important et dépendra de la nature du document reproduit.

Les taux utilisés par la BnF sont décrits dans le [référentiel BnF "Format de fichier image"](https://www.bnf.fr/sites/default/files/2018-11/ref_num_fichier_image_v2.pdf). Ces taux ont été définis par une étude menée à la BnF fondée sur l’évaluation du « bruit » produit par les numériseurs. Il est fortement recommandé aux institutions patrimoniales souhaitant utiliser JPEG 2000 comme format de préservation de leurs numérisation de suivre strictement les exigences exprimées par la BnF dans ce référentiel, et notamment celles sur le taux de compression.

Il est également fortement recommandé d’intégrer aux JPEG 2000 couleur le profil colorimétrique de l’image de la manière spécifiée dans le référentiel, section 2.3. La BnF utilise le profil Adobe 98 mais d’autres profils peuvent être choisis selon l’usage (profil plus limité pour la diffusion, par ex. sRGB, ou plus large pour la conservation, par ex. DonRGB).

« Le nombre de niveau de résolution requis est 10. » 

Afin de rendre les fichiers JPEG 2000 résilients en cas d’altération, il est également fortement recommandé d’utiliser les marqueurs de reprise indiqués dans le [référentiel BnF "Format de fichier image"](https://www.bnf.fr/sites/default/files/2018-11/ref_num_fichier_image_v2.pdf), section 2.7.

Il est recommandé d’intégrer des informations descriptives et de provenance sous la forme de métadonnées internes au format [XMP](XMP). On pourra s’inspirer des pratiques BnF décrites à la section 4 du [référentiel BnF "Format de fichier image"](https://www.bnf.fr/sites/default/files/2018-11/ref_num_fichier_image_v2.pdf).

## Métadonnées internes
Lorsque le format peut embarquer des métadonnées internes, qu'elles soient descriptives ou techniques, on signalera dans cette section le type d’information et le formalisme de ces métadonnées.
## Outils
Les outils recommandés par la BnF sont
- pour la production, la [bibliothèque logicielle `Kakadu`](http://kakadusoftware.com/), dans sa version 7.2.1 ou postérieure ;
- pour la visualisation, la [bibliothèque logicielle `Kakadu`](http://kakadusoftware.com/) (notamment l'outil [kdu_show](https://kakadusoftware.com/documentation-support/kdu_show/)) ou un visualiseur compatible IIIF.
- pour la caractérisation, l'outil [`JHOVE`](http://jhove.openpreservation.org/) ;
- pour la validation, l'outil [`Jpylyzer`](http://jpylyzer.openpreservation.org/), dans sa version 1.10.1 ou postérieure.

## Format(s) de métadonnées de caractérisation
[Metadata for Images in XML (MIX)](http://www.loc.gov/standards/mix/)