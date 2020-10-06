## JPEG 2000 BnF ![Statut](https://img.shields.io/badge/-validée-success)

## Description
Cette entrée décrit le standard d’encodage et de compression d’images JPEG 2000 ainsi que son format conteneur dans son profil d’application BnF.

L’encodage JPEG 2000 supporte une compression par ondelettes sélective (les zones identifiées comme moins riches en information seront davantage compressées).

## Sociabilité
Bien que les appareils photographiques ne puissent produire des images JP2, et que les navigateurs ne gèrent pas nativement ce format, les institutions patrimoniales sont nombreuses à l’avoir choisi (BnF, _Library of Congress_, _Wellcome Library_, _British Library_, etc.). En outre, sa variante pour l’image animée, Motion JPEG 2000, a été plus largement adoptée et est souvent proposée par les caméras numériques comme format de sortie. 

## Relations à d’autres formats
Le format JPEG 2000 n'a pas de relation particulière avec le format JPEG, cependant les deux formats sont maintenus par le même groupe de travail international [_Joint Photographic Experts Group_](https://jpeg.org/index.html?langsel=fr).

## Versions
La question des versions n'est pas pertinente pour ce format.

## Contenu
Le format conteneur JP2 peut embarquer des flux complémentaires au flux image JPEG 2000 (transparence, informations sur le profil couleur et autres métadonnées).

## Organisme de maintenance et documentation de référence
Le format JPEG 2000 est maintenu par le groupe de travail international [_Joint Photographic Experts Group_](https://jpeg.org/index.html?langsel=fr). Il a fait l'objet de la norme ISO/IEC 15444. Cette dernière comprend 16 parties en 2019, dont le coût total est estimé à environ 2500 €. Néanmoins, la principale est la première, qui définit les caractéristiques principales de l'algorithme de compression. Cette première partie est [disponible gratuitement](https://www.itu.int/rec/T-REC-T.800/fr) sous sa forme approuvée en 2002 sur le site de l'ITU.

La British Library a réalisé une évaluation de ce format pour la préservation à long terme, accessible sur https://wiki.dpconline.org/images/7/70/JP2_Assessment_v1.3.pdf
## Identifiants
|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q931783](https://www.wikidata.org/wiki/Q931783)    |
|   Bibliothèque du Congrès  |    [fdd000143](http://www.loc.gov/preservation/digital/formats/fdd/fdd000143.shtml)   |
| PRONOM        |   [x-fmt/392](https://www.nationalarchives.gov.uk/pronom/x-fmt/392), [fmt/463](https://www.nationalarchives.gov.uk/pronom/fmt/463)     |
| Just Solve the File Format Problem      |   [JPEG 2000](http://fileformats.archiveteam.org/wiki/JPEG_2000)     |

## Caractéristiques techniques
Deux types de compression existent (sans pertes/« _lossless_ » : RCT pour _Reversible Component Transfer_ / avec pertes/« _lossy_ » : ICT pour _Irreversible Component Transfer_), avec plusieurs niveaux de compression différents. La conversion sans pertes garantit une réduction conséquente du poids des données tout en restant **totalement** réversible. La conversion avec pertes est plus efficace que la compression JPEG ; elle permet de définir le taux de compression souhaité, ce qui devient un enjeu important et doit dépendre de la nature du document reproduit.

Les taux utilisés par la BnF sont décrits dans le [référentiel BnF "Format de fichier image"](https://www.bnf.fr/sites/default/files/2018-11/ref_num_fichier_image_v2.pdf). Ces taux ont été définis par une étude menée à la BnF fondée sur l’évaluation du « bruit » produit par les numériseurs. Il est fortement recommandé aux institutions patrimoniales souhaitant utiliser JPEG 2000 comme format de préservation de leurs numérisations de suivre strictement les exigences exprimées par la BnF dans ce référentiel, et notamment celles sur le taux de compression, ou à défaut de n'utiliser qu'une compression sans pertes.

Il est nécessaire d’intégrer aux JPEG 2000 couleur le profil colorimétrique de l’image de la manière spécifiée dans le référentiel, section 2.3. La BnF utilise le profil Adobe 98 mais d’autres profils peuvent être choisis selon l’usage (profil plus limité pour la diffusion, par ex. sRGB, ou plus large pour la conservation, par ex. DonRGB).

A condition d’utiliser les marqueurs de reprise (voir le [référentiel BnF "Format de fichier image"](https://www.bnf.fr/sites/default/files/2018-11/ref_num_fichier_image_v2.pdf), section 2.7), le format JPEG 2000 est considéré comme particulièrement résilient en cas d’altération (voir Buonora (Paolo), Liberati (Franco), « A Format for Digital Preservation of Images: A Study on JPEG 2000 File Robustness » dans _D_Lib_, 2008, vol. 14, numéro 7/8, consultable sur [http://www.dlib.org/dlib/july08/buonora/07buonora.html](http://www.dlib.org/dlib/july08/buonora/07buonora.html)).

On trouvera sur le [registre des risques pesant sur les formats de fichiers](http://wiki.opf-labs.org/display/TR/JP2), maintenu par l'_Open Preservation Foundation_ quelques problèmes identifiés sur le format JPEG 2000.

## Métadonnées internes
Il est recommandé d’intégrer des informations descriptives et de provenance sous la forme de métadonnées internes au format [XMP](XMP). On pourra s’inspirer des pratiques BnF décrites à la section 4 du [référentiel BnF "Format de fichier image"](https://www.bnf.fr/sites/default/files/2018-11/ref_num_fichier_image_v2.pdf).

## Outils
Les outils recommandés par la BnF sont les suivants.
- Pour la production, la [bibliothèque logicielle `Kakadu`](http://kakadusoftware.com/), dans sa version 7.2.1 ou postérieure. Dans une démarche de production de fichiers JPEG 2000, la BnF recommande l'utilisation de cet outil afin de convertir les fichiers bruts après qu'ils auront subi toutes les opérations de post-production. En effet, la sortie en JPEG 2000 des logiciels de numérisation est rarement assez paramétrable pour correspondre aux exigences du référentiel BnF. 
- Pour la visualisation, la [bibliothèque logicielle `Kakadu`](http://kakadusoftware.com/) (notamment l'outil [kdu_show](https://kakadusoftware.com/documentation-support/kdu_show/)) ou un visualiseur compatible [IIIF](https://fr.wikipedia.org/wiki/International_Image_Interoperability_Framework) (sous réserve que l'image soit diffusée par un serveur IIIF).
- Pour la caractérisation et la validation, l'outil [`Jpylyzer`](http://jpylyzer.openpreservation.org/), dans sa version 2.0.0 ou postérieure.

## Format de métadonnées de caractérisation
Les rapports techniques de l'outil [`Jpylyzer`](http://jpylyzer.openpreservation.org/) sont convertis par la BnF vers le formalisme recommandé de métadonnées techniques pour les images : [Metadata for Images in XML (MIX)](http://www.loc.gov/standards/mix/).

## Usage ou présence dans les collections de la BnF
Le format JPEG 2000 a été adopté par la BnF comme format préférentiel pour la numérisation de documents plans à partir de l'année 2015, en remplacement progressif du format [TIFF](TIFF).