# MPEG-2 (container) H.262 (codec vidéo) MPEG-2 layer II (codec audio) ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description

**MPEG-2** est la seconde génération de la norme du _Moving Picture Experts Group_, intitulée *« Codage générique des images animées et du son associé »*, qui définit les aspects de compression de l’image et du son, ainsi que le transport des données à travers des réseaux pour la télévision numérique. Cette fiche décrit à la fois les formats conteneurs MPEG-2, le format du flux vidéo H.262 (MPEG-2 part 2) et le format du flux audio MPEG-2 layer II (MPEG-2 part 3).

Le type MIME le plus couramment utilisé, et reconnu par l'IETF, est `video/mpeg`, mais on note l'utilisation de quatre sous-types également officiels liés à chaque format conteneur (`video/mpv` pour _MPEG-1 or -2 Elementary Stream_, `video/mp2t` pour _MPEG-2 Transport Stream*_, `video/mp1s` pour _MPEG-1 Systems Stream_ et `video/mp2p` pour _MPEG-2 Program Stream_) ainsi que d'autres types MIME officieux.

Il est normalisé à partir de 1994 sous l'identifiant ISO/IEC 13618 (CPO-DOC). Il s’inspire largement du premier standard **MPEG-1**, mais fait appel à des outils optimisés et adaptés aux besoins de production, stockage et diffusion de programmes audiovisuels de la SD (720 x 576) à la HD (1920 x 1080).

La quasi-totalité des brevets portant sur le  format MPEG-2 a expiré, en 2018 pour les derniers d'entre eux en vigueur aux États-Unis (CPO-LIB).

Le format du flux vidéo est parfois également nommé « H.262 », identifiant de la norme strictement équivalente portée par l'[UIT](https://www.itu.int/fr/Pages/default.aspx).
## Sociabilité

MPEG-2 a largement été utilisé comme format de signaux de télévision numérique transmis par ondes hertziennes, câble et satellite. Il spécifie également le format des films et programmes distribués sur DVD et autres disques. Les chaînes de télévision, téléviseurs, lecteurs DVD et autres équipements sont souvent conçus selon cette norme.

Les fichiers MPEG-2 sont conservés dans ce format par la _Library of Congress_. Il était cependant question, en 2012, de migrations futures vers MXF avec un flux vidéo JPEG 2000 compressé sans perte, format actuellement utilisé par le Packard Campus.

## Relations à d’autres formats
MPEG-2 ne doit pas être confondu avec [MPEG-1/2 layer II (MP2)](https://en.wikipedia.org/wiki/MPEG-1_Audio_Layer_II), parfois abrégé en MP2, qui est un codec audio avec pertes.
## Versions
La norme MPEG-2 définit plusieurs formats conteneurs selon l'usage prévu du contenu vidéo. On peut citer en particulier les conteneurs suivants.
* MPEG _Program Stream_ (« MPEG-PS », « PS » ou « _Program Stream_ ») pour des supports stables comme le DVD. Ce conteneur est défini par la norme MPEG-1 partie 1 et repris par la norme MPEG-2 partie 1 et son équivalent UIT H.222.0.
* MPEG _Transport Stream_ (« MPEG-TS », « MTS » ou « _Transport Stream_ », extensions .ts ou .m2ts) pour des usages de diffusion _broadcast_ (télévision par câble ou satellite, notamment) où la transmission peut être instable. Ce conteneur est défini par la norme ISO/IEC 13818-1 (_Systems_) et son équivalent UIT H.222.0.

Le codec vidéo MPEG-2 partie 2 définit un certain nombre de profils et de niveaux. Tous les profils ne sont pas utilisés à égalité ; les profils suivants semblent les plus répandus (classés par niveau de qualité croissant) :
* _Simple_, utilisé comme format de diffusion ;
* _Main_, utilisé comme format de diffusion ou pour la production et la transmission _broadcast_ ;
* _4:2:2_, utilisé pour la production et la transmission _broadcast_, parfois comme format de diffusion.
## Contenu
Cette fiche décrit le format MPEG-PS avec un flux vidéo au format MPEG-2 part 2 (H.262) et un flux audio au format MPEG-1/2 layer II.

Pour mémoire, on signalera que le conteneur MPEG-PS peut également contenir un flux audio aux formats [MPEG-1/2 layer II](https://en.wikipedia.org/wiki/MPEG-1_Audio_Layer_II) ou [MPEG-2 layer III (MP3)](MP3), bien que l'on trouve également d'autres codecs comme [AAC](AAC) ou [AC-3 (Dolby Digital](https://fr.wikipedia.org/wiki/Dolby_Digital#Dolby_Digital). La gestion du multi-canal dépend du codec utilisé.
## Organisme de maintenance et documentation de référence

MPEG-2 est normalisé par la norme ISO/IEC 13618 : « Codage générique des images animées et du son associé », qui comporte, en avril 2021, onze parties. Celles concernées par cette fiche sont les parties 1 à 3. Les aspects Systèmes (synchronisation, transport, stockage) décrivent les formats conteneurs et sont définis dans la partie 1 : [ISO/CEI 13818-1](https://www.iso.org/fr/standard/74427.html), correspondant strictement à la norme UIT H.222. Le format du flux audio vidéo, en particulier la méthode de compression, est défini dans les parties 2, [ISO/CEI 13818-2](https://www.iso.org/fr/standard/61152.html) (vidéo) et 3, [ISO/CEI 13818-3](https://www.iso.org/fr/standard/22991.html) (son), correspondant à la norme UIT H.262.

Les parties 1 et 2 de MPEG-2 ont été développées en collaboration avec l'UIT-T et ont un numéro de catalogue correspondant dans la série de recommandations UIT-T qui en diffuse [une version gratuite](https://www.itu.int/rec/T-REC-H.262-201202-I/en).
## Identifiants
|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q28018471](https://www.wikidata.org/wiki/Q28018471)    |
|   Bibliothèque du Congrès  |    [fdd000335](https://www.loc.gov/preservation/digital/formats/fdd/fdd000335.shtml) pour la famille de formats<br>[fdd000033](https://www.loc.gov/preservation/digital/formats/fdd/fdd000033.shtml) pour le profil _Simple_<br>[fdd000032](https://www.loc.gov/preservation/digital/formats/fdd/fdd000032.shtml) pour le profil _Main_<br>[fdd000034](https://www.loc.gov/preservation/digital/formats/fdd/fdd000034.shtml) pour le profil _4:2:2_<br>[fdd000028](https://www.loc.gov/preservation/digital/formats/fdd/fdd000028.shtml) pour le codec vidéo (H.262) |
| PRONOM        |   [x-fmt/386](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=660)     |
| Just Solve the File Format Problem      |   [MPEG-2](http://fileformats.archiveteam.org/wiki/MPEG-2)     |
## Caractéristiques techniques
**Mesures techniques de protection (CPO-PRO)** : MPEG-2 partage avec MPEG-4 les mêmes mécanismes de protection, décrits dans le document [Intellectual Property Management and Protection in MPEG Standards](https://datatracker.ietf.org/documents/LIAISON/file944.htm).

## Métadonnées internes

MPEG-2 spécifie des métadonnées techniques dans les en-têtes des _macroblocks_, des images, des séquences, etc. nécessaires à la lecture du flux vidéo.

MPEG-2 n'a en revanche pas spécifié de formalisme pour des métadonnées descriptives, ce qui a conduit le groupe MPEG à normaliser MPEG-7 pour combler cette lacune.

## Outils connus par la BnF
L'outil d'analyse et d'extraction de métadonnées techniques pour la BnF est [`MediaInfo`](https://mediaarea.net/fr/MediaInfo), qui dispose d'une sortie native dans le format de métadonnées de caractérisation préféré par la BnF, MPEG-7.

**TS Analyser** est un logiciel gratuit qui permet l’analyse du contenu de transport streams (flux de transport) MPEG-2 de signaux de télévision numérique DVB.
À partir d’un fichier au format .TS ou .MPG, TSAnalyser permet de charger un transport stream et d'afficher sous forme d’arborescence les tables PSI/SI obligatoires définies par les normes DVB et MPEG-2, telles que PAT, PMT, NIT, BAT, SDT, EIT …
TS Analyser affiche sous format graphique l’utilisation des PID, les débits de vidéo, les débits d’audio, etc.

On mentionnera également si l'une des versions de l'outil est préférable à une autre.

S’il en existe plusieurs pour une même fonction, le ou les outil(s) effectivement utilisé(s) par la BnF est (sont) identifiés par des caractères **gras**.

## Usage ou présence dans les collections de la BnF

Avant de lui préférer le format [MP4](MP5) [H.264](H264) [AAC](AAC), la BnF a utilisé le format MPEG-2 H.262, avec un flux audio non compressé ou MP2 pour ses campagnes de numérisation des images animées.

Bien que datant de 2009, le document _Ecrire un cahier des charges de numérisation_...

~~Pour la définition standard (SD) :
* _Main profile_ @ _Main level_, avec une quantification de 8 bits, un débit constant de 6 ou 12 Mb/s, un sous-échantillonnage de la chrominance de 4:2:0 et un GOP de 12 ;~~