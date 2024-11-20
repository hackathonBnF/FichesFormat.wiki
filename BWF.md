# _Broadcast Wave Format_ (BWF) / _Multichannel BWF_ (MBWF) ![Statut](https://img.shields.io/badge/-en_cours-yellow)

_Note : les termes en **gras** sont ceux des critères de préservation mentionnés dans le document général de recommandations._

## Description

Le format **BWF** (_Broadcast Wave Format_) a été mis au point par [l'EBU](https://www.ebu.ch/home) _Project Group P/DAPA (Digital Audio Production and Archiving_), en étroite collaboration avec l'industrie audio. Il vise à fournir un moyen d'échanger des programmes musicaux ou documents audionumériques entre différents environnements de radiodiffusion, et entre des équipements basés sur différentes plates-formes informatiques. Cela permet de s’affranchir des différences dans les formats de fichiers natifs ou propriétaires ; des différents systèmes d'exploitation des fabricants ; et du mauvais formalisme ou intégration des métadonnées présentes dans les fichiers audio.

Le BWF est un format de fichier pour les données audio, compatible avec le modèle ISO-OSI pour l'échange d'informations.
Le format Broadcast Wave Format est basé sur le format de fichier audio **WAVE** et spécifié dans le [_Resource Interchange File Format_](https://fr.wikipedia.org/wiki/Resource_Interchange_File_Format) de Microsoft.

Les fichiers RIFF sont constitués de blocs de base appelés "chunks". Un chunk est un bloc de données, contenant généralement un ou plusieurs types d'informations spécifiques. Chaque fichier BWF est composé d’un en-tête de fichier suivi d'un certain nombre de _chunks_ dont certains sont obligatoires comme le chunk spécial d'extension <bext>  et d'autres sont facultatifs.

Pour le moment, seuls les fichiers PCM linéaires et les fichiers de code MPEG sont pris en charge par BWF.

Les spécifications détaillées de l'extension du BWF à d'autres types de données audio et des autres blocs de données ratifiés par l'UER sont publiées dans des suppléments (1 à 7). Le MBWF (_Multi-channel Broadcast Wave Format_) spécifie la prise en charge de fichiers multicanaux et du **WAVE RF64**, qui rend possible l'utilisation de fichiers audio plus volumineux (plus de 4 Gio) - cette variante de BWF est également nommée « BW64 ». L'UER a dernièrement défini d'autres extensions pour transporter ou pointer vers des données spécifiques à certaines applications, par exemple l'audio multicanal, les métadonnées Dolby, les métadonnées ADM (_Audio Definition Model_) ou toute donnée XML.

## Relations à d’autres formats
BWF est une restriction du format [WAVE] ; il se distingue de ce dernier par l'ajout d'un _chunk_ `bext` contenant des métadonnées décrites ci-dessous. Néanmoins, les suppléments à la norme EBU Tech 3285 définissant le BWF intègrent des considérations qui touchent à d'autres _chunks_ et qui seraient donc à considérer comme des spécialisations de la norme WAVE.

Le standard ADM (_Audio Definition Model_) définit un autre ensemble de métadonnées décrivant le positionnement et l'usage des pistes/canaux, qui peut également être embarqué dans un fichier WAVE comportant des métadonnées BWF. Ce standard est décrit dans la norme [EBU Tech 3364 / ITU R-BS.2076](https://www.itu.int/rec/R-REC-BS.2076-2-201910-I/en) et son empaquetage dans un fichier WAVE est décrit dans la norme ITU-R BS.2088-1 (section 8) et dans le supplément 7 à la norme EBU Tech 3285 (voir [la section « Organisme de maintenance et documentation de référence » ci-dessous](#organisme-de-maintenance-et-documentation-de-reference).

## Versions
S’il a différentes versions successives ayant un impact significatif sur la durabilité des données. On évoquera ici le niveau de **stabilité** (CPO-STA) du format. Si le format définit des profils spécifiques (par exemple, "High profile" pour H.264), en particulier s'ils permettent de déduire l'usage prévu du contenu par le créateur, on les détaillera ici.
## Contenu / Conteneur
On détaille ici la nature des **contenus additionnels embarqués** (CPO-ADD) et leurs usages. La section en lien [Métadonnées internes](#Métadonnées) fournit plus de détails sur ce type de contenu précis.

Dans le cas d'un format conteneur, on précisera les formats ou les codecs embarqués des différents flux de données. Dans le cas d’un codec, on précisera dans quels conteneurs il peut être embarqué, et s’il existe un rapport particulier avec l’un d’eux.
## Organisme de maintenance et documentation de référence
Le format BWF a été originellement développé par la _European Broadcast Union (EBU)_ sous l'identifiant EBU Tech 3285, qui comprend en plus du document initial sept suppléments :
* [_EBU Tech 3285, Specification of the Broadcast Wave Format (BWF) Version 2_](https://tech.ebu.ch/docs/tech/tech3285.pdf) ;
* [_EBU Tech 3285s1-1997 BWF, Supplement 1 : MPEG audio_](https://tech.ebu.ch/docs/tech/tech3285s1.pdf) ;
* [_EBU Tech 3285s2-2001 BWF, Supplement 2 : Capturing Report_](https://tech.ebu.ch/docs/tech/tech3285s2.pdf) ;
* [_EBU Tech 3285s3-2001 BWF, Supplement 3 : Peak Envelope Chunk_](https://tech.ebu.ch/docs/tech/tech3285s3.pdf) ;
* [_EBU Tech 3285s4-2003 BWF, Supplement 4 : <link> chunk_](https://tech.ebu.ch/docs/tech/tech3285s4.pdf) ;
* [_EBU Tech 3285s5-2018 BWF, Supplement 5 : Storing and transferring metadata as XML - axml Chunk_](https://tech.ebu.ch/docs/tech/tech3285s5.pdf) ;
* [_EBU Tech 3285s6-2009 BWF, Supplement 6 : Dolby Metadata, - dbmd chunk_](https://tech.ebu.ch/docs/tech/tech3285s6.pdf) ;
* [_EBU Tech 3285s7-2009 BWF, Supplement 7 : ID references from each track in a BWF ADM - chna Chunk_](https://tech.ebu.ch/docs/tech/tech3285s7.pdf).

L'ITU, équivalent international de l'EBU, a adopté cette norme sous l'identifiant ITU-R BS.1352. La [version 4 de cette norme](https://www.itu.int/rec/recommendation.asp?lang=en&parent=R-REC-BS.1352-4-202305-I) comprend la norme EBU Tech 3285 mentionnée ci-dessous et plusieurs de ses suppléments.

En 2007, l'EBU publie une version 64-bits de BWF, sous l'identifiant EBU Tech 3306, reprise par l'ITU sous l'identifiant ITU-R BS.2088 et dont la dernière version publiée est la [ITU-R BS.2088-1](https://www.itu.int/rec/R-REC-BS.2088-1-201910-I/en) (2019).

Les 
* [_EBU Tech 3352 : THE CARRIAGE OF IDENTIFIERS IN THE BROADCAST WAVE FORMAT (BWF)_](https://tech.ebu.ch/docs/tech/tech3352.pdf) ;
* [_EBU Tech 3364 : Audio Definition Model (ADM) metadata specification_](https://tech.ebu.ch/docs/tech/tech3364v2_0.pdf) ;

Recommendations de l'EBU : 
* [_R97-1999 : Exchange of sound programmes as BWF files on CD and DVD_](https://tech.ebu.ch/docs/r/r097.pdf) ;
* [_R98-1999 : Format for the CodingHistory filed in BWF files_](https://tech.ebu.ch/docs/r/r098.pdf) ;
* [_R085-2004 : Use of the Broadcast Wave Format for exchange of audio data_](https://tech.ebu.ch/docs/r/r085.pdf) ;
* [_R111-2007 : Multichannel use of the BWF audio file format (MBWF)_](https://tech.ebu.ch/docs/r/r111.pdf) ;
* [_R099-2011 : Unique Source Identifier (USID) for use in the field of the Broadcast Wave Format_](https://tech.ebu.ch/docs/r/r099.pdf) ;

La _British Library_ a réalisé [une évaluation de ce format](https://wiki.dpconline.org/images/4/46/WAV_Assessment_v1.0.pdf) pour la préservation à long terme.
## Identifiants
|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q27526426](https://www.wikidata.org/wiki/Q27526426) pour le format de fichier BWF, version 0<br>[Q27526471](https://www.wikidata.org/wiki/Q27526471) pour le format de fichier BWF, version 1<br>[Q27526504](https://www.wikidata.org/wiki/Q27526504) pour le format de fichier BWF, version 2    |
|   Bibliothèque du Congrès  |    [fdd000356](https://www.loc.gov/preservation/digital/formats/fdd/fdd000356.shtml) pour le format de fichier BWF, version 1<br>[fdd000357](https://www.loc.gov/preservation/digital/formats/fdd/fdd000357.shtml) pour le format de fichier BWF, version 2<br>[fdd000003](https://www.loc.gov/preservation/digital/formats/fdd/fdd000003.shtml) pour le format de fichier BWF, version 1 avec Audio LPCM<br>[fdd000359](https://www.loc.gov/preservation/digital/formats/fdd/fdd000359.shtml) pour le format de fichier BWF, version 2 avec Audio LPCM  |
| PRONOM        |   [fmt/1](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=735) pour le format de fichier BWF, version 0<br>[fmt/2](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=656)  pour le format de fichier BWF, version 1<br>[fmt/527](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=1314)  pour le format de fichier BWF, version 2<br>[fmt/703](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=1502)  pour le format de fichier BWF, version 0 avec Audio LPCM<br>[fmt/704](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=1502)  pour le format de fichier BWF, version 1 avec Audio LPCM<br>[fmt/705](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=1504)  pour le format de fichier BWF, version 2 avec Audio LPCM<br>[fmt/709](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=1508)  pour le format de fichier BWF, version 0 avec Extention<br>[fmt/710](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=1509)  pour le format de fichier BWF, version 1 avec Extention<br>[fmt/711](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=1510)  pour le format de fichier BWF, version 2 avec Extention<br>[fmt/713](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=1512)  pour le format de fichier BWF RF64   |
| Just Solve the File Format Problem      |   [BWF](http://fileformats.archiveteam.org/wiki/BWF)      |
## Caractéristiques techniques
On décrira ici les caractéristiques techniques ayant un impact sur la durabilité des données, en particulier sur les critères de **compacité** (CPO-COM, notamment le ou les algorithme(s) de compression disponibles), **simplicité** (CPO-SIM), **mécanismes de protection** (CPO-PRO), **robustesse** (CPO-ROB), **transparence** (CPO-TRA) et **indépendance / autonomie** (CPO-AUT).
## Métadonnées internes

Dans la Vesion 2 du BWF, le chunk spécial d'extension « bext » peut contenir un nombre important de champs : _Description, Originator, OriginatorReference, OriginationDate, OriginationTime, TimeReferenceLow, TimeReferenceHigh, Version, SMPTE UMID (Unique Material Identifier), LoudnessValue, LoudnessRange, MaxTruePeakLevel, MaxMomentaryLoudness, MaxShortTermLoudness_.

Dans le chunk « bext », le champ (_CodingHistory_)  contient des détails sur l'ensemble des éléments utilisés lors  du transfert d’un document.

Dans le chunk « levl », contient des informations sur les niveaux de crête des signaux audio dans le fichier.

Dans le chunk « axml », permet le stockage et le transfert de métadonnées au format XML 1.0 ou ultérieur.

Dans le chunk « qlty », le champ (_Quality Report_) contient des informations décrivant tous les événements pertinents affectant la qualité du signal sonore enregistré.

Dans le chunk « qlty », le champ (_Cue Sheet_) est une liste d'événements marqués d'un horodatage exact et d'une description plus poussée du signal sonore.

Le chunk « chna » a pour objectif de lier chaque piste du fichier BWF avec ses métadonnées ADM (_Audio Definition Model_) associées et permet un accès plus rapide aux ID ADM. Les spécifications des métadonnées ADM sont définies dans la norme  [ITU-R BS 2076-2](https://www.itu.int/dms_pubrec/itu-r/rec/bs/R-REC-BS.2076-2-201910-I!!PDF-E.pdf) de l'ITU.

## Outils connus par la BnF
Le [module WAVE de l'outil JHOVE](http://jhove.openpreservation.org/modules/wave/) intègre dans son processus de validation des contrôles liés à la [spécification EBU de WAVE, versions 0 à 2](https://tech.ebu.ch/docs/tech/tech3285.pdf), mais ceux-ci se limitent à identifier la version de BWF.

L'outil [BWF MetaEdit](https://mediaarea.net/BWFMetaEdit), développé par MediaArea, permet de visualiser et d'éditer [toutes les métadonnées internes RIFF/WAVE et BWF recommandées par la _Federal Agencies Digital Guidelines Initiative (FADGI)_ pour les métadonnées internes des fichiers BWF issus de la numérisation](http://www.digitizationguidelines.gov/guidelines/digitize-embedding.html).
## Usage ou présence dans les collections de la BnF
Lors des dernières campagnes de transfert de cassette DAT, la BnF a utilisé le format BWF afin de récupérer dans un standard reconnu un certain nombre d’information documentaire et technique. Elle s’inspire des recommandations de la Federal Agencies Digitization Guidelines Initiative (FADGI) et définit les valeurs attendues pour les métadonnées spécifiques au format BWF, ainsi que quelques métadonnées définies par le standard RIFF pour le chunk « INFO ».

Métadonnées internes attendues : Originator (nom du producteur), OriginatorReference (Identifiant préférentiel attribué par le producteur), OriginationDate (date de création du fichier), Version (version de BWF), CodingHistory (ensemble des éléments décrivant chaque opération importante réalisée sur le fichier), IARL (lieu d'archivage), INAM (titre au moment de la dématérialisation/numérisation) et ICOP (provenance si connue).
Sont aussi attendue des informations de  MediaTimePoint (_timestamp_) et MediaDuration permettant la synchronisation de fichiers issus de transferts de DAT avec _timecode_.

Des fichiers au format BWF sont présents dans les collections de la BnF. Ils proviennent généralement de de dons comprenant des enregistrements issus d’enregistreurs audio professionnels ou de pistes audio séparées liées à des documents vidéo.
