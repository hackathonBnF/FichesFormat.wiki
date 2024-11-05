# FFMPEG video codec version 1 (FFV1) (codec) ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description

FFV1 est un codec vidéo _open source_ intra-trame et sans perte qui a été développé spécifiquement pour la conservation à long terme des archives audiovisuelles. Il a été créé en 2003 par le développeur Michael Niedermayer afin de disposer d'un format de flux vidéo _open source_ pour le logiciel [`ffmpeg`](https://ffmpeg.org/). FFV1 s'appuie sur des technologies éprouvées et déjà anciennes pour éviter les risques liés aux brevets logiciels (**CPO-LIB**).

Le format FFV1 est très adapté à la préservation à long terme : il est exempt de tout brevet, il dispose d'une compression sans perte donc réversible, et son lien avec ffmpeg, devenu outil de référence sur la vidéo, lui garantit une prise en charge dans tous les contexte où ffmpeg est utilisé.

## Qualité et caractéristiques du flux

Le flux vidéo d'un fichier FFV1 peut présenter toutes les tailles, de la SD (720x480 ou 720x576) à la 8K, et ce quel que soit le ratio image. Il permet de gérer toutes les valeurs de sous-échantillonnage de la chrominance, de 4:1:1 à 4:4:4.

FFV1 gère les images en niveaux de gris, YUV et RVB, avec ou sans canal alpha (transparence), sans limitation en matière de profondeur d'échantillonnage (en pratique, on constate des valeurs de 8 à 16 bits par composante).

Il gère enfin les modes progressif et entrelacé.

## Sociabilité

FFV1 est compatible avec de nombreux logiciels et systèmes d'exploitation, ce qui facilite son utilisation et son intégration dans les workflows de conservation et de diffusion des archives audiovisuelles.
En résumé, le FFV1 est un codec vidéo sans perte très performant et fiable, qui garantit la conservation à long terme des vidéos tout en permettant une réduction significative de la taille des fichiers. C'est une solution idéale pour les projets d'archivage et de préservation du patrimoine audiovisuel.

Bien qu'il ne s'agisse pas d'un format de diffusion, plusieurs outils grand public sont capables de le lire (VLC, Windows Media Player) ou l'exploiter (VirtualDub, outil de montage simple).

FFV1 est très largement utilisé par les institutions de conservation pour les images animées (New York Public Library, British Film Institute, la Cinémathèque française, etc.) et les prestataires de numérisation vidéo (par ex., [MWA Services](https://www.mwa-services.net/)).

## Relations à d'autres formats

Le flux audio accompagnant le flux vidéo FFV1 peut être un flux PCM non compressé ou être encodé en [FLAC](FLAC).

## Versions

La version actuelle est la version 3. Les versions de FFV1 sont les suivantes :

* Version 0 : Première version stable de FFV1, publiée en 2006 ;
* Version 1 : publiée en 2009, elle ajoute essentiellement le support d'autres profondeurs d'échantillonnage ;
* Version 2 : disponible seulement sous forme expérimentale, elle n'a jamais été publiée officiellement ;
* Version 3 : publiée en 2013, elle ajoute notamment les empreintes numériques CRC par trame et des métadonnées internes.

Une version 4 est en cours d'élaboration.

Contrairement à [AVC/H.264](H264) ou [ProRes](ProRes), le format FFV1 ne définit pas de profils de performance.

## Conteneur

Le format FFV1 peut être embarqué dans différents formats conteneurs :
* [Matroska (MKV)](MKV) est généralement utilisé par la communauté de la préservation numérique car libre également, et normalisé à l'IETF dans un processus parallèle ;
* [AVI](AVI) ;
* MXF.

## Organisme de maintenance et documentation de référence

Depuis 2021, FFV1 fait l'objet d'une RFC (norme d'Internet maintenue par l'IETF) : [RFC 9043](https://www.rfc-editor.org/rfc/rfc9043), de statut _informational_.

## Identifiants

|  Registre    |   Identifiant  |
| :------------| :------------- |
| Wikidata   |     [Q579857](https://www.wikidata.org/wiki/Q579857)    |
| Bibliothèque du Congrès  |   [fdd000341](https://www.loc.gov/preservation/digital/formats/fdd/fdd000341.shtml) (codec)<br/> [fdd000349](https://www.loc.gov/preservation/digital/formats/fdd/fdd000349.shtml) (combo AVI + FFV1)<br/> [fdd000343](https://www.loc.gov/preservation/digital/formats/fdd/fdd000343.shtml) (combo MKV + FFV1) |
| Just Solve the File Format Problem  |   [FFV1](http://fileformats.archiveteam.org/wiki/FFV1)     |

## Caractéristiques techniques

### Robustesse

Depuis sa version 2, FFV1 permet d'associer à chaque pavé (_slice_) une empreinte CRC-32. Ce mécanisme d'empreinte numérique interne renforce sa **résilience (CPC-ROB)**. Lors de l'encodage avec l'outil ffmpeg, il est nécessaire de spécifier l'option [`-slicecrc 1`](https://trac.ffmpeg.org/wiki/Encode/FFV1#FFV1version3) pour activer ce mécanisme dans le fichier produit.

Le nombre de pavés par image est paramétrable, et va de 4 à 1023 ([une liste des valeurs autorisées](https://avpres.net/FFmpeg/im_FFV1) est disponible sur le site reto.ch).

A noter que plus le découpage est important et plus l’encodeur (et le décodeur) utilisera des ressources machine et le temps de codage / décodage sera important.

### Compacité
La compression FFV1 permet d'atteindre un ratio de compression d'environ 40 % par rapport au même flux non compressé.

L'algorithme de compression FFV1 est **intra-trame**, (la compression est interne à chaque image, à l'inverse de la compression inter-trames, qui élimine la redondance sur une succession d'images). Cela rend le format adapté à la post-production. En outre, cela permet d'éviter la propagation des erreurs de compression d'une image à une autre. Il est [relativement simple](https://retokromer.ch/publications/JFP_96.html) **(CPO-SIM)**, comparé notamment à l'algorithme [JPEG 2000](JPEG2000) sans perte, donc plus rapide que lui et avec un ratio de compression légèrement supérieur (**CPO-COM**). Le ratio de compression entre le format de flux vidéo [V210](V210) et FFV1 est approximativement de 65% (le débit de FFV1 étant variable, cette valeur peut varier selon le contenu des images).

Chaque image (_frame_) du flux FFV1 est découpé en pavés (_slices_) qui peuvent disposer chacune d'une empreinte CRC-32 (CPO-ROB). Ce découpage permet également le [_multi-threading_](https://fr.wikipedia.org/wiki/Multithreading), donc l'accélération des processus d'encodage et décodage si le matériel le permet.

|               |                               | Résolution SD (720 x 576) | Résolution HD (1920 x 1080) |
|---------------|-------------------------------|---------------------------|--------------------------------|
|               | Cadence / Espace colorimétrique | Poids estimé pour 1 heure | Poids estimé pour 1 heure    |  
| FFV1 10 bits  |    25i   422                  | 42 Go                     | 140.6  Go                    |
| FFV1  8 bits  |    25i   420                  | 28 Go                     |  82.3  Go                    |

Pour un usage de préservation à long terme, le [wiki ffmpeg](https://trac.ffmpeg.org/wiki/Encode/FFV1) recommande de faire la compression en deux passes : la première vise à réunir de l'information en vue d'obtenir un taux de compression optimal lors de la seconde - cela au prix, bien sûr, d'un temps d'encodage plus important.

## Outils connus par la BnF

L'outil FFPLAY est capable de lire divers types de fichiers audio et vidéo. Il prend en charge de nombreux codecs et formats de conteneurs, à fortiori les codecs de FFMPEG.

Réaliser des opérations de post-production nécessite une transformation vers un codec adapté à l'édition (par exemple, [ProRes](ProRes)).

FFMPEG permet aussi de convertir tout type de fichier pivot dans le codec FFV1 pour toutes les versions. En outre, un [décodeur en Go](https://github.com/dwbuiten/go-ffv1) a été développé.

L'outil d'analyse et d'extraction de métadonnées techniques pour la BnF est [MediaInfo](https://mediaarea.net/fr/MediaInfo), qui dispose d'une sortie native dans le format de métadonnées de caractérisation préféré par la BnF, MPEG-7.

L'outil [ffmpeg](https://www.ffmpeg.org/) permet le décodage et la conversion de ce format vers des formats de diffusion, comme par exemple le [MP4](https://github.com/hackathonBnF/FichesFormat/wiki/MP4) [H.264](https://github.com/hackathonBnF/FichesFormat/wiki/H264).

Le logiciel MediaConch de MediaArea permet de valider les fichiers FFV1, ce logiciel est proposé en GUI et en CLI. MKV Validator permet de valider des fichiers MKV.

La société MediaArea, sponsorisée par de nombreuses institutions de conservation internationales, a développé l'outil [RAWcooked](https://mediaarea.net/RAWcooked) qui permet de convertir un flux vidéo brut (une séquence d'images en [TIFF](TIFF) ou [DPX](https://fr.wikipedia.org/wiki/Digital_Picture_Exchange)) vers un fichier [MKV](MKV) FFV1 [FLAC](FLAC). (Cette transformation est intégralement réversible.)

## Usage ou présence dans les collections de la BnF

Le Codec FFV1 sera utilisé pour la numérisation des bandes EIAJ et 1 Pouce B, C et IVC de la BnF.
Ces bandes magnétiques datant des années 70 ne pourront être lues qu'une seule fois en raison de la difficulté de lecture de ces supports fragiles.