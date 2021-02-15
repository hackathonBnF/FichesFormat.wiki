# H.264 (codec) ![Statut](https://img.shields.io/badge/-en_cours-yellow)
## Description
H.264, également nommé "MPEG-4 AVC" (_Advanced Video Coding_), ou "MPEG-4 Part 10" est un [codec](https://fr.wikipedia.org/wiki/Codec) normalisé de compression vidéo avec perte développé par le [Joint Video Team (JVT)](https://www.itu.int/en/ITU-T/studygroups/2017-2020/16/Pages/video/jctvc.aspx), groupe de travail issu de l'[ISO/CEI Moving Picture Experts Group (MPEG)](https://fr.wikipedia.org/wiki/Moving_Picture_Experts_Group) et de l'[UIT-T Q.6/SG16 Video Coding Experts Group (VCEG)](https://en.wikipedia.org/wiki/Video_Coding_Experts_Group). La première version de la norme a été approuvée en mai 2003 et a été régulièrement révisée avec l'ajout d'extensions jusqu'à mai 2019. Ce codec vise obtenir un bon ratio entre la qualité et des débits limités, tout en conservant un niveau de complexité limité. La variété de ses profils lui permet de répondre à des usages différents, avec des résolutions variables. 

Bien que documenté, le codec H.264 est protégé par un ensemble de brevets déposés par différents organismes. Son usage **commercial** est conditionné au paiement d'une redevance auprès de la société de gestion [MPEG LA](https://www.mpegla.com/).

À l'origine en 1998, l'UIT-T lança ce projet dans le but de créer un codec permettant de réduire de plus de moitié le débit binaire des fichiers des standards de l’époque (MPEG-2, H.263 et MPEG-4 Part 2), de créer une interface simple afin d’adapter le codec aux différents protocoles de transport (vidéophonie, streaming, télévision, HD,  mobile),  mais aussi de pouvoir l’implémenter à faible coût dans les appareils.
Le codec H.264/AVC est donc adapté à une très grande variété de réseaux et systèmes (diffusion télévision numérique, VOD, Blu-ray, streaming RTP/IP, et systèmes de téléphonie).

## Sociabilité

H.264 est un des codecs vidéo les plus répandus auprès du grand public et des professionnels de la vidéo (le rapport [_Video Developer Report_ de 2019](https://cdn2.hubspot.net/hubfs/3411032/Bitmovin%20Magazine/Video%20Developer%20Report%202019/bitmovin-video-developer-report-2019.pdf) indique que 91% des développeurs utilisent ce codec). Il s'agit du format majoritaire utilisé pour la production de disque Blu-Ray ; il est également très couramment utilisé par les plates-formes de diffusion vidéo en ligne (Netflix, Amazon Prime, Youtube, etc.). C'est également dans ce standard qu'est transmise la télévision numérique terrestre (TNT) en Europe.

## Relations à d’autres formats
Schématiquement, le codec H.264 est précédé par H.262, qui avait déjà pour but la transmission de vidéo à bas débit, et est suivi par H.265 (MPEG-4 HEVC) visant l'échange de vidéos de haute qualité. Le JVT a élaboré une extension à la norme H.264 (annexe G) : les spécifications [Codage vidéo scalable (SVC)](https://fr.wikipedia.org/wiki/Codage_vid%C3%A9o_scalable), puis sur la norme [HEVC (*High Efficiency Video Coding*)](https://fr.wikipedia.org/wiki/H.265/HEVC).

Ce codec ne doit pas être confondu avec « MPEG-4 part 2 », qui désigne le codec H.262.

## Versions
Le standard définit sept ensembles de profils, chacun déterminé par un usage précis. Ils sont ci-dessous classés par niveau de qualité croissant :
* **Baseline Profile (BP)** : principalement pour les applications à bas coût qui utilisent peu de ressources, ce profil est très utilisé dans les applications mobiles et de visioconférence.
* **Main Profile (MP)** : à l'origine, prévu pour les applications grand public de diffusion et de stockage, ce profil a perdu de l'importance quand le profil High a été ajouté avec le même objectif.
* **Extended Profile (XP)** : prévu pour la diffusion en flux (streaming) des vidéos, ce profil a des capacités de robustesse à la perte de données et de changement de flux.
* **High Profile (HiP)** : prévu pour la diffusion et le stockage sur disque, en particulier pour la télévision haute définition (HD DVD, Blu-ray, TNT), il s'agit du profil de loin le plus couramment utilisé.
* **High 10 Profile (Hi10P)** : ce profil va au-delà des applications grand public et s'appuie sur le profil High — ajoutant jusqu'à 10 bits de précision par pixel.
* **High 4:2:2 Profile (Hi422P)** : ce profil principalement fait pour les applications professionnelles, s'appuie sur le profil High 10 — ajoutant le support pour la quantification 4:2:2 jusqu'à 10 bits par pixel.
* **High 4:4:4 Profile (Hi444P)** : ce profil s'appuie sur le profil High 4:2:2 — ajoutant le support pour la quantification 4:4:4, jusqu'à 12 bits par pixel et en plus le support pour un mode sans perte efficace.

En outre, la norme contient quatre profils supplémentaires définis comme des spécialisations de trois des sept profils qui utilisent la prédiction intra-trame. Ces profils sont principalement destinés à des applications professionnelles (caméra ou système de montage, par exemple) :
* **High 10 Intra Profile** : Le High 10 Profile limité à l'utilisation du all-Intra.
* **High 4:2:2 Intra Profile** : Le High 4:2:2 Profile limité à l'utilisation du all-Intra.
* **High 4:4:4 Intra Profile** : Le High 4:4:4 Profile limité à l'utilisation du all-Intra.
* **CAVLC 4:4:4 Intra Profile** : Le High 4:4:4 Profile limité à l'utilisation du all-Intra et du CAVLC codage entropique (non compatible CABAC).

En raison de l'extension **SVC** (*Scalable Video Coding*), la norme contient trois profils scalables supplémentaires, qui sont définis comme une combinaison du profil H.264/AVC pour la couche de base et des outils qui réalisent l'extension scalable :
* **Scalable Baseline Profile** : Principalement destiné aux applications de vidéoconférence, de téléphonie mobile et de surveillance, ce profil s'appuie sur une version limitée du profil de base H.264/AVC
* **Scalable High Profile** : Ciblant principalement les applications de diffusion et de streaming, ce profil s'appuie sur le High Profile H.264/AVC.
* **Scalable Constrained High Profile** : Un sous-ensemble du "*Scalable High Profile*" destiné principalement aux applications de communication en temps réel. 
* **Scalable High Intra Profile** : Ciblant principalement les applications de production, ce profil *Scalable High Profile* est limité à une utilisation *all-Intra*.

En raison de l'extension **MVC** (*Multiview Video Coding*), la norme contient deux profils multi-vues :
* **Stereo High Profile** : Ce profil cible la vidéo stéréoscopique à deux vues (3D) et combine les outils du profil High profile avec les capacités de prédiction entre vues de l'extension MVC.
* **Multiview High Profile** : Ce profil prend en charge deux ou plusieurs vues en utilisant à la fois la prédiction inter-images (temporelle) et la prédiction inter-vues MVC, mais ne prend pas en charge les images de champ et le codage trame-trame adapté aux macroblocs.

L'extension **MFC** (*Multi-resolution Frame-Compatible*) a permis d'ajouter deux autres profils : 
* **MFC High Profile** : A profile for stereoscopic coding with two-layer resolution enhancement.
* **MFC Depth High Profile** 
L'extension 3D-AVC a permis d'ajouter deux autres profils :
* **Multiview Depth High Profile** : Ce profil prend en charge le codage conjoint de la carte de profondeur et des informations de texture vidéo pour une meilleure compression du contenu vidéo 3D.
* **Enhanced Multiview Depth High Profile** : Un profil amélioré pour un codage multi-vues combiné avec des informations de profondeur.

En 2015, le JVT a développé de nouvelles extensions connues sous le nom Fidelity Range Extensions (FRExt). Ces extensions prennent en charge une quantification plus élevée (10-bit et 12-bit) et des structures de chrominance plus précises (YUV 4:2:2 et YUV 4:4:4) et visent des applications professionnelles (post-production, tournage). Plusieurs autres fonctionnalités ont aussi été adoptées pour améliorer la qualité subjective en haute définition, ou pour des besoins spécifiques (codage sans perte, support d'autres espaces de couleurs).

## Contenu

Il existe un lien structurel entre le format conteneur MPEG-4 et le codec H.264 : le premier est normalisé dans la partie 14 de la norme MPEG-4 (elle-même basée sur la partie 12 : "Format ISO de base pour les fichiers médias"), le second dans la partie 10.

Le codec H.264 supporte des résolutions allant jusqu'à la 8K.

## Organisme de maintenance et documentation de référence
Développé par le _Motion Picture Experts Group_ (MPEG), le codec H.264 a pour organisme de maintenance l'Union internationale des télécommunications (UIT-T), qui en diffuse [une version gratuite](https://www.itu.int/rec/T-REC-H.264-201906-I/en). Le standard a été porté à l'ISO : il s'agit de la norme ISO/IEC 14496-10 "Technologies de l'information — Codage des objets audiovisuels — Partie 10: Codage visuel avancé".

Un résumé conséquent de chaque partie de la norme MPEG-4 est disponible sur le site https://mpeg.chiariglione.org/standards/mpeg-4.

## Identifiants

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q212633](https://www.wikidata.org/wiki/Q212633)    |
| Bibliothèque du Congrès  |   [fdd000081](https://www.loc.gov/preservation/digital/formats/fdd/fdd000081.shtml) pour le H.264/MPEG-4 AVC<br>[fdd000082](https://www.loc.gov/preservation/digital/formats/fdd/fdd000082.shtml) pour le H.264/MPEG-4 AVC Baseline Profile<br>[fdd000083](https://www.loc.gov/preservation/digital/formats/fdd/fdd000083.shtml) pour le H.264/MPEG-4 AVC Main Profile<br>[fdd000084](https://www.loc.gov/preservation/digital/formats/fdd/fdd000084.shtml) pour le H.264/MPEG-4 AVC Extended Profile<br>[fdd000215](https://www.loc.gov/preservation/digital/formats/fdd/fdd000215.shtml) pour le H.264/MPEG-4 AVC High Profile<br>[fdd000216](https://www.loc.gov/preservation/digital/formats/fdd/fdd000216.shtml) pour le H.264/MPEG-4 AVC High 10 Profile<br>[fdd000217](https://www.loc.gov/preservation/digital/formats/fdd/fdd000217.shtml) pour le H.264/MPEG-4 AVC High 4:2:2 Profile<br>[fdd000218](https://www.loc.gov/preservation/digital/formats/fdd/fdd000218.shtml) pour le H.264/MPEG-4 AVC High 4:4:4 Profile<br>[fdd000162](https://www.loc.gov/preservation/digital/formats/fdd/fdd000162.shtml) pour le H.264/MPEG-4 AVC Non-FRExt Extensions |
| Just Solve the File Format Problem      |   [H.264](http://fileformats.archiveteam.org/wiki/H.264)     |

_Note : le registre de formats PRONOM ne dispose pour le moment que d'[une entrée succincte sur MPEG-4](https://www.nationalarchives.gov.uk/pronom/fmt/199)._

## Caractéristiques techniques

**Compacité :** le H.264/AVC cumule de nombreuses techniques d'encodage (prédiction temporelle et spatiale, adaptation des transformées discrètes, codage entropique, adaptatif ou de longueur variable, filtrage, deux modes d’entrelacement, etc.). Ces méthodes sont efficaces, et permettent, à qualité égale, de limiter le débit par rapport à MPEG-2 H.262, autorisant ainsi l'échange de vidéo haute définition. La méthode de compression très majoritairement utilisée pour encoder en H.264 est non réversible, mais il est théoriquement possible de compresser sans perte tout ou partie des zones d'image, bien que cette méthode ait pour conséquence des volumétries beaucoup plus conséquentes.

**Complexité** : Les méthodes mentionnées précédemment confèrent à H.264 une plus grande compacité que les normes précédentes, mais également une complexité supérieure. La flexibilité introduite par ses sept profils, dix extensions, et vingt niveaux y contribue également.

**Robustesse** : des mécanismes de résilience sont introduits dès le profil Baseline, et complétés dans le profil Extended, afin d'augmenter la tolérance aux erreurs lors de la transmission réseau. En outre, la structuration de H.264 en deux couches (*layers*) conceptuelles améliore la résilience. La couche VCL (*Video Coding Layer*) spécifie les méthodes de compression tandis que la couche NAL (*[Network Abstraction Layer](https://en.wikipedia.org/wiki/Network_Abstraction_Layer)*) concerne l'adaptation aux protocoles de transport. Les données sont transmises en unités NAL précédées d'un marqueur spécifique, ce qui permet aux décodeurs de se resynchroniser en cas de défaillance de la transmission réseau. Pour plus de détails, on se reportera à l'article de Till Halbach et Steffen Olsen, _Error robustness evaluation of H.264/MPEG4 AVC_, 2004, Proc SPIE, 5308, p. 617-627, doi:10.1117/12.522766, consultable sur https://www.researchgate.net/publication/248595612_Error_robustness_evaluation_of_H264MPEG4_AVC.

Les différents niveaux (*levels*) correspondent à la définition d'un certain nombre de paramètres qui permettent aux décodeurs de limiter les ressources mémoire et calculatoires nécessaires pour décoder une vidéo.
| N° de niveau |  macroblocs max/s | taille max image (macroblocs) | débit max pour les profils Baseline, Extended et Main Profile  | débit max pour le profil High | débit max pour le profil High 10|débit max pour les profils High 4:2:2 et 4:4:4 | exemple de définition et images par seconde dans ce niveau |
|------|-------|----------|-------------------------------|-------------------------------|--------------------------------|--------------------------------|-------------------------------|
|**1**|1 485 |99|64 kbit/s |80 kbit/s |192 kbit/s |256 kbit/s |28×96/30,9 176×144/15,0|
|**1b** |1 485 |99|128 kbit/s |160 kbit/s |384 kbit/s |512 kbit/s |128×96/30,9 176×144/15,0 |
|**1.1** |3 000 |396|192 kbit/s |240 kbit/s |576 kbit/s |768 kbit/s |176×144/30,3 320×240/10,0 |
|**1.2** |6 000 |396|384 kbit/s |480 kbit/s |1152 kbit/s |1536 kbit/s |176×144/60,6 320×240/20,0 352×288/15,2 |
|**1.3** |11 880 |396|768 kbit/s |960 kbit/s |2304 kbit/s |3072 kbit/s |352×288/30,0 |
|**2**|11 880 |396|2 Mbit/s |2,5 Mbit/s |6 Mbit/s |8 Mbit/s |352×288/30,0 |
|**2.1** |19 800 |792|4 Mbit/s |5 Mbit/s |12 Mbit/s |16 Mbit/s |352×480/30,0 352×576/25,0 |
|**2.2** |20 250 |1 620 |4 Mbit/s |5 Mbit/s |12 Mbit/s |16 Mbit/s |720×480/15,0 352×576/25,6 |
|**3**|40 500 |1 620 |10 Mbit/s |12,5 Mbit/s |30 Mbit/s |40 Mbit/s |720×480/30,0 720×576/25,0 |
|**3.1** |108 000 |3 600 |14 Mbit/s |17,5 Mbit/s |42 Mbit/s |56 Mbit/s |1280×720/30,0 720×576/66,7 |
|**3.2** |216 000 |5 120 |20 Mbit/s |25 Mbit/s |60 Mbit/s |80 Mbit/s |1280×720/60,0 |
|**4**|245 760 |8 192 |20 Mbit/s |25 Mbit/s |60 Mbit/s |80 Mbit/s |1920×1080/30.1 2048×1024/30,0 |
|**4.1** |245 760 |8 192 |50 Mbit/s |62,5 Mbit/s |150 Mbit/s |200 Mbit/s |1920×1080/30,1 2048×1024/30,0 |
|**4.2** |522 240 |8 704 |50 Mbit/s |62,5 Mbit/s |150 Mbit/s |200 Mbit/s |1920×1080/64,0 2048×1088/60,0 |
|**5**|589 824 |22 080 |135 Mbit/s |168,75 Mbit/s |405 Mbit/s |540 Mbit/s |1920×1080/72,3 2560×1920/30,7 |
|**5.1** |983 040 |36 864 |240 Mbit/s |300 Mbit/s |720 Mbit/s |960 Mbit/s |1920×1080/120,5 4096×2048/30,0 |
|**5.2** |2 073 600 |36 864 |240 Mbit/s |300 Mbit/s |720 Mbit/s |960 Mbit/s |1920×1080/1720 4096×2160/60,0 |
|**6**|4177920|139264|240 Mbit/s ||||2048×1536@300 4096×2160@120 8192×4320@30 |
|**6.1** |8355840|139264|480 Mbit/s ||||2048×1536@300 4096×2160@240 8192×4320@60 |
|**6.2** |16711680|139264|800 Mbit/s ||||4096x2304@300 8192×4320@120 |

## Métadonnées internes

H.264 est un flux de données vidéo et ne porte donc pas de métadonnées descriptives ; celles-ci, lorsqu'elles existent, sont codées dans le format conteneur associé.

## Outils

_Attention, les décodeurs ne traitent pas nécessairement tous les profils listés ci-dessus._

Un outil de manipulation et de transcodage est [`ffmpeg`](https://ffmpeg.org).

L'outil de caractérisation utilisé par la BnF est [`MediaInfo`](https://mediaarea.net/fr/MediaInfo).

## Format de métadonnées de caractérisation

Le format MPEG-7 est le format de métadonnées techniques utilisé par la BnF pour ce format. Il s'agit de l'un des formats de sortie natif de l'outil [`MediaInfo`](https://mediaarea.net/fr/MediaInfo).

## Usage ou présence dans les collections de la BnF

Depuis quelques années la BnF numérise certains documents avec un codec H.264 High Profile, niveau 4.1 (abrégé en `HiP@4.1L`) :
* Pour un signal SD (720 X 576 ), avec un sous-échantillonnage de la chrominance à 4:2:0 et des débits de 5, 10 20 Mb/s, ou à 4:2:2 et 50 Mb/s. 
* Pour un signal HD (1920 X 1080), avec un sous-échantillonnage de la chrominance à 4:2:0 et un débit de 10 Mb/s, ou à 4:2:2 à 100 Mb/s. 

Par ailleurs, le H.264 est utilisé pour la diffusion sur Gallica.

Dans les collections de la BnF sont présents, au titre du Dépôt légal ou de divers dons et dépôts, des documents encodés avec le codec H.264.