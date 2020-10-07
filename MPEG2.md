# Structure des fiches Format ![Statut](https://img.shields.io/badge/-validée-success)

Positionner l'un des statut d'avancement à côté du titre en recopiant le code fourni :
* ![Statut](https://img.shields.io/badge/-en_cours-yellow) `![Statut](https://img.shields.io/badge/-en_cours-yellow)`
* ![Statut](https://img.shields.io/badge/-à_valider-blue) `![Statut](https://img.shields.io/badge/-à_valider-blue)`
* ![Statut](https://img.shields.io/badge/-validée-success) `![Statut](https://img.shields.io/badge/-validée-success)`

## Description

Bien que MPEG-2 soit au cœur de la plupart des formats de DVD, il ne les spécifie pas complètement. Les institutions régionales peuvent l'adapter à leurs besoins en restreignant et en augmentant les aspects de la norme. 
## Sociabilité
Une évaluation du niveau d’adoption du format, de sa(ses) communauté(s) d'utilisateurs et du niveau de support logiciel et matériel.
MPEG-2 a largement été utilisé comme format de signaux de télévision numérique. Il spécifie également le format des films et programmes distribués sur DVD et autres disques. Les chaînes de télévision, téléviseurs, lecteurs DVD et autres équipements sont souvent conçus selon cette norme. 
Les fichiers MPEG-2 sont conservés dans ce format pour le court terme par la Bibliothèque du Congrès, il était cependant question, en 2012, de migrations futures vers MXF_OP1a_JP2_LL, format actuellement utilisé par le Packard Campus.

## Relations à d’autres formats
Si le format est une extension, une restriction ou s’inspire simplement d’un autre format.
## Versions
S’il a différentes versions ayant un impact significatif sur la durabilité des données.
## Contenu
Pour un format conteneur, s’il embarque des fichiers d’autres formats ou les codecs supportés pour les différents trains d'octets.
## Organisme de maintenance et documentation de référence
MPEG-2 est la deuxième de plusieurs normes développées par le Moving Pictures Expert Group (MPEG) et est une norme internationale (ISO / IEC 13818). Les parties 1 et 2 de MPEG-2 ont été développées en collaboration avec l'UIT-T et ont un numéro de catalogue respectif dans la série de recommandations UIT-T qui en diffuse [une version gratuite](https://www.itu.int/rec/T-REC-H.262-201202-I/en).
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
> MPEG-2 est une norme actuellement en 9 parties. Les trois premières parties de MPEG-2 ont atteint le statut de norme internationale, d'autres parties sont à différents niveaux d'achèvement :
* ISO/IEC 13818-1:2000 Information technology -- Generic coding of moving pictures and associated audio information: Systems 
* ISO/IEC 13818-2:2000 Information technology -- Generic coding of moving pictures and associated audio information: Video 
* ISO/IEC 13818-3:1998 Information technology -- Generic coding of moving pictures and associated audio information -- Part 3: Audio 
* ISO/IEC 13818-4:1998 Information technology -- Generic coding of moving pictures and associated audio information -- Part 4: Conformance testing 
* ISO/IEC 13818-4:1998/Cor 2:1998 
* ISO/IEC 13818-4:1998/Amd 1:1999 Advanced Audio Coding (AAC) conformance testing 
* ISO/IEC 13818-4:1998/Amd 2:2000 System target decoder model 
* ISO/IEC 13818-4:1998/Amd 3:2000 Additional audio conformance bitstreams 
* ISO/IEC TR 13818-5:1997 Information technology -- Generic coding of moving pictures and associated audio information -- Part 5: Software simulation 
* ISO/IEC TR 13818-5:1997/Amd 1:1999 Advanced Audio Coding (AAC) 
* ISO/IEC 13818-6:1998 Information technology -- Generic coding of moving pictures and associated audio information -- Part 6: Extensions for DSM-CC 
* ISO/IEC 13818-6:1998/Cor 1:1999 
* ISO/IEC 13818-6:1998/Amd 1:2000 Additions to support data broadcasting 
* ISO/IEC 13818-6:1998/Amd 2:2000 Additions to support synchronized download services, opportunistic data services and resource announcement in broadcast and interactive services 
* ISO/IEC 13818-7:1997 Information technology -- Generic coding of moving pictures and associated audio information -- Part 7: Advanced Audio Coding (AAC) 
* ISO/IEC 13818-7:1997/Cor 1:1998 
* ISO/IEC 13818-9:1996 Information technology -- Generic coding of moving pictures and associated audio information -- Part 9: Extension for real time interface for systems decoders 
* ISO/IEC 13818-10:1999 Information technology -- Generic coding of moving pictures and associated audio information -- Part 10: Conformance extensions for Digital Storage Media Command and Control (DSM-CC) 

## Métadonnées internes
Lorsque le format peut embarquer des métadonnées internes, qu'elles soient descriptives ou techniques, on signalera dans cette section le type d’information et le formalisme de ces métadonnées.
## Outils
Outils recommandés par la BnF pour réaliser
- la caractérisation (l’extraction de métadonnées techniques ou de provenance signifiantes),
- la validation (la conformité à la spécification) du format,
- et, le cas échéant, la production ou la conversion.

**TS Analyser** est un logiciel gratuit qui permet l’analyse du contenu de transport streams (flux de transport) MPEG-2 de signaux de télévision numérique DVB.
À partir d’un fichier au format .TS ou .MPG, TSAnalyser permet de charger un transport stream et d'afficher sous forme d’arborescence les tables PSI/SI obligatoires définies par les normes DVB et MPEG-2, telles que PAT, PMT, NIT, BAT, SDT, EIT …
TS Analyser affiche sous format graphique l’utilisation des PID, les débits de vidéo, les débits d’audio, etc.

On mentionnera également si l'une des versions de l'outil est préférable à une autre.

S’il en existe plusieurs pour une même fonction, le ou les outil(s) effectivement utilisé(s) par la BnF est (sont) identifiés par des caractères **gras**.
## Format(s) de métadonnées de caractérisation
Lors du versement de Paquets d'informations dans son magasin numérique, la BnF met en œuvre, pour les fichiers dans des formats qu'elle connaît ou maîtrise, un outil d'analyse (cité dans la section [Outils](#Outils)) qui produit un rapport technique sur le fichier. Ce rapport suit de préférence un formalisme standard qu'on cite ici, avec un lien vers la fiche décrivant le format de métadonnées techniques en question.

_Note : les outils mentionnés ne proposent pas toujours une sortie dans le formalisme souhaité. Il est dans ce cas nécessaire d’opérer une conversion._