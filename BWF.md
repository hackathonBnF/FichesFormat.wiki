# _Broadcast Wave Format_ (BWF) ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description

Le format **BWF** (_Broadcast Wave Format_) a été mis au point par la [_European Broadcast Union_ (EBU)](https://www.ebu.ch/home) _Project Group P/DAPA (Digital Audio Production and Archiving_), en étroite collaboration avec l'industrie audio. Il vise à fournir un moyen d'échanger des programmes musicaux ou documents audionumériques entre différents environnements de radiodiffusion, et entre des équipements basés sur différentes plates-formes informatiques. Cela permet de s’affranchir des différences dans les formats de fichiers natifs ou propriétaires, des différents systèmes d'exploitation des fabricants et du mauvais formalisme ou intégration des métadonnées présentes dans les fichiers audio.

Le format Broadcast Wave Format est une spécialisation du format de fichier audio **[WAVE](WAVE)**, lui-même fondé sur la structure de fichier [_Resource Interchange File Format_](https://fr.wikipedia.org/wiki/Resource_Interchange_File_Format) de Microsoft.

Les spécifications détaillées de l'extension du BWF à d'autres types de données audio et des autres blocs de données ratifiés par l'EBU sont publiées dans des suppléments (1 à 7). À partir de 2006, une évolution de BWF, le MBWF (_Multi-channel Broadcast Wave Format_), est normalisée. Il correspond à une spécialisation du WAVE RF64 avec des métadonnées BWF pour gérer les fichiers audio plus volumineux (plus de 4 Gio) à la suite de la généralisation des programmes multicanaux - cette variante de BWF est également nommée « BW64 ». L'EBU a dernièrement défini d'autres extensions pour transporter ou pointer vers des données spécifiques à certaines applications, par exemple l'audio multicanal, les métadonnées Dolby, les métadonnées ADM (_Audio Definition Model_) ou toute donnée XML.

Le format BWF dispose de spécifications publiées (**CPO-DOC**) et diffusées gratuitement, et aucun brevet d'utilisation ne porte sur lui (**CPO-LIB**). Sa simplicité, sa transparence et les métadonnées d'échange avancées qu'il spécifie en font un bon format de préservation, bien que l'absence de compression des flux audio qu'il embarque généralement produise des fichiers volumineux (**CPO-COM**).

## Relations à d’autres formats
BWF est une spécialisation du format [WAVE] ; il se distingue de ce dernier par l'ajout d'un _chunk_ `bext` contenant des métadonnées décrites ci-dessous. Néanmoins, les suppléments à la norme EBU Tech 3285 définissant le BWF intègrent des considérations qui touchent à d'autres _chunks_ et qui seraient donc à considérer comme des spécialisations de la norme WAVE. En pratique, BWF et MBWF / BW64 sont considérés comme les formats successeurs de WAVE / WAVE RF64.

Le standard ADM (_Audio Definition Model_) définit un autre ensemble de métadonnées décrivant le positionnement et l'usage des pistes/canaux, qui peut également être embarqué dans un fichier WAVE comportant des métadonnées BWF. Ce standard est décrit dans la norme [EBU Tech 3364 / ITU R-BS.2076](https://www.itu.int/rec/R-REC-BS.2076-2-201910-I/en) et son empaquetage dans un fichier WAVE est décrit dans la norme ITU-R BS.2088-1 (section 8) et dans le supplément 7 à la norme EBU Tech 3285 (voir [la section « Organisme de maintenance et documentation de référence » ci-dessous](#organisme-de-maintenance-et-documentation-de-reference).

## Versions
Trois versions successives ont été publiées :
* Version 0, initiale, en 1997 ;
* Version 1, en 2001, qui ajoute un champ pour exprimer un identifiant [UMID](https://en.wikipedia.org/wiki/Unique_Material_Identifier).
* Version 2, en 2011, qui ajoute notamment la mesure de l'intensité sonore.

## Contenu

Le format conteneur BWF était, dans sa version 0, prévu pour embarquer un flux PCM, mais autorisait implicitement d'autres formats de flux audio. Le supplément 1 à la norme la précise et décrit l'embarquement de flux aux formats MPEG-1/2 layer I et II.

Comme les fichiers WAVE, les fichiers RIFF sont constitués de blocs de base appelés _chunks_, qui correspondent à des blocs de données contenant un ou plusieurs types d'informations spécifiques. Chaque fichier BWF est composé d’un en-tête de fichier suivi d'un certain nombre de _chunks_ dont certains sont obligatoires comme le _chunk_ spécial d'extension <bext>, tandis que d'autres sont facultatifs.

## Organisme de maintenance et documentation de référence
Le format BWF a été originellement développé par l'EBU sous l'identifiant EBU Tech 3285, qui comprend en plus du document initial sept suppléments :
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

D'autres documents de l'EBU, principalement des recommandations, concernent le BWF : 
* [_EBU Tech 3352 : THE CARRIAGE OF IDENTIFIERS IN THE BROADCAST WAVE FORMAT (BWF)_](https://tech.ebu.ch/docs/tech/tech3352.pdf)
* [_R97-1999 : Exchange of sound programmes as BWF files on CD and DVD_](https://tech.ebu.ch/docs/r/r097.pdf) ;
* [_R98-1999 : Format for the CodingHistory filed in BWF files_](https://tech.ebu.ch/docs/r/r098.pdf) - reprise dans l'annexe 1 de l'ITU-R BS.1352 ;
* [_R085-2004 : Use of the Broadcast Wave Format for exchange of audio data_](https://tech.ebu.ch/docs/r/r085.pdf) ;
* [_R111-2007 : Multichannel use of the BWF audio file format (MBWF)_](https://tech.ebu.ch/docs/r/r111.pdf) ;
* [_R099-2011 : Unique Source Identifier (USID) for use in the field of the Broadcast Wave Format_](https://tech.ebu.ch/docs/r/r099.pdf) ;

L'[évaluation de la _British Library_ sur le format WAVE](https://wiki.dpconline.org/images/4/46/WAV_Assessment_v1.0.pdf) traite également de BWF.

## Identifiants

Extension : devrait être `.wav`, mais la norme encourage une certaine tolérance des implémentations envers des extensions erronées telles que `.bwf`, qui se retrouvent parfois dans les données échangées.

Type MIME : `audio/x-wav`, mais les variantes citées dans [la fiche WAVE](WAVE#identifiants) peuvent aussi exister.

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q27526426](https://www.wikidata.org/wiki/Q27526426) pour le format de fichier BWF, version 0<br>[Q27526471](https://www.wikidata.org/wiki/Q27526471) pour le format de fichier BWF, version 1<br>[Q27526504](https://www.wikidata.org/wiki/Q27526504) pour le format de fichier BWF, version 2    |
|   Bibliothèque du Congrès  |    [fdd000356](https://www.loc.gov/preservation/digital/formats/fdd/fdd000356.shtml) pour le format de fichier BWF, version 1<br>[fdd000357](https://www.loc.gov/preservation/digital/formats/fdd/fdd000357.shtml) pour le format de fichier BWF, version 2<br>[fdd000003](https://www.loc.gov/preservation/digital/formats/fdd/fdd000003.shtml) pour le format de fichier BWF, version 1 avec Audio LPCM<br>[fdd000359](https://www.loc.gov/preservation/digital/formats/fdd/fdd000359.shtml) pour le format de fichier BWF, version 2 avec Audio LPCM  |
| PRONOM        |   [fmt/1](https://www.nationalarchives.gov.uk/PRONOM/fmt/1) pour le format de fichier BWF, version 0<br>[fmt/2](https://www.nationalarchives.gov.uk/PRONOM/fmt/2)  pour le format de fichier BWF, version 1<br>[fmt/527](https://www.nationalarchives.gov.uk/PRONOM/fmt/527) pour le format de fichier BWF, version 2<br>[fmt/703](https://www.nationalarchives.gov.uk/PRONOM/fmt/703) pour le format de fichier BWF, version 0 avec Audio LPCM<br>[fmt/704](https://www.nationalarchives.gov.uk/PRONOM/fmt/704) pour le format de fichier BWF, version 1 avec Audio LPCM<br>[fmt/705](https://www.nationalarchives.gov.uk/PRONOM/fmt/705) pour le format de fichier BWF, version 2 avec Audio LPCM<br>[fmt/706](https://www.nationalarchives.gov.uk/PRONOM/fmt/706) pour le format de fichier BWF, version 0 avec Audio MPEG<br>[fmt/707](https://www.nationalarchives.gov.uk/PRONOM/fmt/707) pour le format de fichier BWF, version 1 avec Audio MPEG<br>[fmt/708](https://www.nationalarchives.gov.uk/PRONOM/fmt/708) pour le format de fichier BWF, version 2 avec Audio MPEG<br>[fmt/709](https://www.nationalarchives.gov.uk/PRONOM/fmt/709) pour le format de fichier BWF, version 0, variante WAVEFORMATEXTENSIBLE<br>[fmt/710](https://www.nationalarchives.gov.uk/PRONOM/fmt/710) pour le format de fichier BWF, version 1, variante WAVEFORMATEXTENSIBLE<br>[fmt/711](https://www.nationalarchives.gov.uk/PRONOM/fmt/711) pour le format de fichier BWF, version 2, variante WAVEFORMATEXTENSIBLE<br>[fmt/713](https://www.nationalarchives.gov.uk/PRONOM/fmt/713) pour le format de fichier BWF RF64   |
| Just Solve the File Format Problem      |   [BWF](http://fileformats.archiveteam.org/wiki/BWF)      |
## Caractéristiques techniques
On décrira ici les caractéristiques techniques ayant un impact sur la durabilité des données, en particulier sur les critères de **compacité** (CPO-COM, notamment le ou les algorithme(s) de compression disponibles), **simplicité** (CPO-SIM), **mécanismes de protection** (CPO-PRO), **robustesse** (CPO-ROB), **transparence** (CPO-TRA) et **indépendance / autonomie** (CPO-AUT).
## Métadonnées internes

Dans la Vesion 2 du BWF, le chunk spécial d'extension « bext » peut contenir les champs suivants :
* `Version` : version de BWF utilisée ;
* `CodingHistory` : liste des processus d'encodage appliqués aux données audio ;
* `Description` : champ de description générale du contenu ;
* `Originator` : nom de la source (producteur) des données audio ;
* `OriginatorReference` : identifiant préférentiel attribué par le producteur ;
* `OriginationDate` et `OriginationTime` : date et heure de création du contenu ;
* `TimeReference` : [_timecode_](https://fr.wikipedia.org/wiki/Timecode_(indicateur)) en nombre d'échantillons depuis minuit ;
* `SMPTE UMID` : identiant _Unique Material Identifier_ ;
* `LoudnessValue`, `LoudnessRange`, `MaxTruePeakLevel`, `MaxMomentaryLoudness` et `MaxShortTermLoudness` afin de décrire l'intensité sonore.

En outre, les normes BWF spécifient l'utilisation d'autres _chunks_ pour des besoins complémentaires :
* Dans le _chunk_ `levl`, des informations sur les niveaux de crête des signaux audio dans le fichier ;
* Dans le _chunk_ `axml`, des métadonnées arbitraires au format XML 1.0 ou ultérieur ;
* Dans le _chunk_ `qlty`, le champ _Quality Report_ qui contient des informations décrivant tous les événements pertinents affectant la qualité du signal sonore enregistré ;
* Dans le chunk `qlty`, le champ _Cue Sheet_ est une liste d'événements marqués d'un horodatage exact et d'une description plus poussée du signal sonore afin d'établir une « table des matières » (début d'un discours, chapitrage, etc.) ;
* Dans le _chunk_ `chna`, l'association entre chaque piste du fichier BWF et ses métadonnées ADM (_Audio Definition Model_).

## Outils connus par la BnF
Le [module WAVE de l'outil JHOVE](http://jhove.openpreservation.org/modules/wave/) intègre dans son processus de validation des contrôles liés à la [spécification EBU de WAVE, versions 0 à 2](https://tech.ebu.ch/docs/tech/tech3285.pdf). Il renvoie notamment, dans son rapport d'analyse, la version de BWF utilisée.

L'outil [BWF MetaEdit](https://mediaarea.net/BWFMetaEdit), développé par MediaArea, permet de visualiser et d'éditer [toutes les métadonnées internes RIFF/WAVE et BWF recommandées par la _Federal Agencies Digital Guidelines Initiative (FADGI)_ pour les métadonnées internes des fichiers BWF issus de la numérisation](http://www.digitizationguidelines.gov/guidelines/digitize-embedding.html).

## Usage ou présence dans les collections de la BnF
Lors des dernières campagnes de transfert de cassette DAT, la BnF a utilisé le format BWF afin de récupérer dans un standard reconnu un certain nombre d’information documentaire et technique. Elle s’inspire des recommandations de la Federal Agencies Digitization Guidelines Initiative (FADGI) et définit les valeurs attendues pour les métadonnées spécifiques au format BWF, ainsi que quelques métadonnées définies par le standard RIFF pour le chunk « INFO ». Ces métadonnées sont listées dans la section 10 « Métadonnées internes » du [référentiel de format audio](https://www.bnf.fr/sites/default/files/2022-09/referentiel_format_fichier_audio_V1.pdf).

Des fichiers au format BWF sont présents dans les collections de la BnF. Ils proviennent généralement de dons comprenant des enregistrements issus d’enregistreurs audio professionnels ou de pistes audio séparées liées à des documents vidéo.
