# H.264 / MPEG-4 AVC ![Statut](https://img.shields.io/badge/-en_cours-yellow)
## Description
H.264 ou MPEG-4 AVC (*Advanced Video Coding*), ou MPEG-4 Part 10 est un codec propriétaire de compression vidéo avec pertes développé conjointement par l'ISO/CEI Moving Picture Experts Group (MPEG) ainsi que l'UIT-T Q.6/SG16 Video Coding Experts Group (VCEG) et est le produit d'un effort de partenariat connu sous le nom Joint Video Team (JVT). La technologie employée est aussi connue sous le nom AVC, pour Advanced Video Coding. Par la suite, le JVT a travaillé sur le concept d'extensibilité en élaborant une extension à la norme H.264 (annexe G) : les spécifications Scalable Video Coding (SVC), puis sur la norme HEVC (*High Efficiency Video Coding*). La première version de la norme a été approuvée en mai 2003 et la plus récente date de mai 2019.

À l'origine en 1998, l'UIT-T lança ce projet dans le but de créer un codec permettant de réduire de plus de la moitié le débit binaire des fichiers des standarts existants à l’époque ((MPEG-2, H.263 et MPEG-4 Part 2), de créer une interface simple afin d’adapter le codec aux différents protocoles de transport (vidéophonie, streaming, télévision, HD,  mobile),  mais aussi de pouvoir l’implémenter à faible coût dans les appareils.
Le codec H.264/AVC est donc adapté à une très grande variété de réseaux et de systèmes (diffusion télévision numérique, VOD, Blu-ray, streaming RTP/IP, et systèmes de téléphonie).
 
En 2015, le JVT a développé de nouvelles extensions connues sous le nom Fidelity Range Extensions (FRExt). Ces extensions ont pour but de prendre en charge une précision de quantification accrue (ajout des codages 10-bit et 12-bit) et une meilleure définition de la chrominance (ajout des structures de quantification YUV 4:2:2 et YUV 4:4:4) et visent des applications professionnelles (post-production, tournage). 
Plusieurs autres fonctionnalités ont aussi été adoptées pour améliorer la qualité subjective en haute définition, ou pour des besoins spécifiques (codage sans perte, support d'autres espaces de couleurs). 

## Sociabilité


## Relations à d’autres formats


## Versions
Le standard inclut sept ensembles de profils, chacun ciblant une classe d'applications précise et sont classés par niveau de qualité croissant :
* **Baseline Profile (BP)** : principalement pour les applications à bas-coût qui utilisent peu de ressources, ce profil est très utilisé dans les applications mobiles et de visioconférence.
* **Main Profile (MP)** : à l'origine, prévu pour les applications grand public de diffusion et de stockage, ce profil a perdu de l'importance quand le profil High a été ajouté avec le même objectif.
* **Extended Profile (XP)** : prévu pour la diffusion en flux (streaming) des vidéos, ce profil a des capacités de robustesse à la perte de données et de changement de flux.
* **High Profile (HiP)** : le profil principal pour la diffusion et le stockage sur disque, en particulier pour la télévision haute définition (HD DVD, Blu-ray, TNT).
* **High 10 Profile (Hi10P)** : ce profil va au-delà des applications grand public et s'appuie sur le profil High — ajoutant jusqu'à 10 bits de précision par pixel.
* **High 4:2:2 Profile (Hi422P)** : ce profil principalement fait pour les applications professionnelles, s'appuie sur le profil High 10 — ajoutant le support pour la quantification 4:2:2 jusqu'à 10 bits par pixel.
* **High 4:4:4 Profile (Hi444P)** : ce profil s'appuie sur le profil High 4:2:2 — ajoutant le support pour la quantification 4:4:4, jusqu'à 12 bits par pixel et en plus le support pour un mode sans perte efficace. 

## Contenu


## Organisme de maintenance et documentation de référence


## Identifiants

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q212633](https://www.wikidata.org/wiki/Q212633)    |
| Bibliothèque du Congrès  |   [fdd000081](https://www.loc.gov/preservation/digital/formats/fdd/fdd000081.shtml) pour le H.264/MPEG-4 AVC<br>[fdd000082](https://www.loc.gov/preservation/digital/formats/fdd/fdd000082.shtml) pour le H.264/MPEG-4 AVC Baseline Profile<br>[fdd000083](https://www.loc.gov/preservation/digital/formats/fdd/fdd000083.shtml) pour le H.264/MPEG-4 AVC Main Profile<br>[fdd000084](https://www.loc.gov/preservation/digital/formats/fdd/fdd000084.shtml) pour le H.264/MPEG-4 AVC Extended Profile<br>[fdd000215](https://www.loc.gov/preservation/digital/formats/fdd/fdd000215.shtml) pour le H.264/MPEG-4 AVC High Profile<br>[fdd000216](https://www.loc.gov/preservation/digital/formats/fdd/fdd000216.shtml) pour le H.264/MPEG-4 AVC High 10 Profile<br>[fdd000217](https://www.loc.gov/preservation/digital/formats/fdd/fdd000217.shtml) pour le H.264/MPEG-4 AVC High 4:2:2 Profile<br>[fdd000218](https://www.loc.gov/preservation/digital/formats/fdd/fdd000218.shtml) pour le H.264/MPEG-4 AVC High 4:4:4 Profile<br>[fdd000162](https://www.loc.gov/preservation/digital/formats/fdd/fdd000162.shtml) pour le H.264/MPEG-4 AVC Non-FRExt Extensions |
| PRONOM        |   [fmt/???](https://www.    |
## Caractéristiques techniques

Le H.264/AVC comprend de nombreuses nouvelles évolutions techniques qui lui permettent de compresser beaucoup plus efficacement les vidéos que les normes précédentes, et fournir plus de flexibilité aux applications dans un grand nombre d'environnements réseau. 
Ces fonctionnalités principales comprennent la prédiction temporelle et spatiale, l’adaptation des transformées discrètes, des techniques sophistiquées de codage (entropique, adaptatif, longueur variable), de filtrage, deux modes d’entrelacement,etc...

H.264 est constitué de deux couches (*layers*) conceptuelles : VCL (*Video Coding Layer*) et NAL (*Network Adaption Layer*). La couche VCL fournit des outils performants pour la compression définis par de profiles et des niveaux, et  le NAL permet l’adaptation des données issus du codage au différents types de destination (transport ou stockage). 
Il est possible de définir les profils et les niveaux avec une énorme variété, **7 profils** (Baseline, Extended, Main, High, High10, High4:2:2, High 4:4:4) peuvent être combinés à **20 niveaux**. Les niveaux sont des limitations sur des paramètres et permettent aux décodeurs de limiter les ressources employées pour le décodage.

## Métadonnées internes


## Outils

L'outil d'analyse et d'extraction de métadonnées techniques est [`MediaInfo`](https://mediaarea.net/fr/MediaInfo).

## Format(s) de métadonnées de caractérisation

**MPEG-7** (ne permet pas encore d'exprimer toutes les caractéristiques)

## Usage ou présence dans les collections de la BnF
