## MPEG 1/2 Audio Layer III (MP3) ![Statut](https://img.shields.io/badge/-en_cours-yellow)
### Description
Le MPEG-1/2 Audio Layer III, plus connu sous son abréviation de MP3, est la spécification audio des standards MPEG-1 et MPEG-2. Il s'agit d'un format de compression audio avec perte fondé sur des recherches psycho-acoustiques menées par le Fraunhofer Institute à partir de la fin des années 1980. La méthode d'encodage repose sur des filtres visant à éliminer les informations sonores peu perceptibles par l'oreille humaine. Elle permet une réduction importante de la taille du flux de données audio tout en conservant une qualité de restitution couramment jugée acceptable, et donne le choix du débit selon le compromis taille-qualité souhaité. A partir de la fin des années 1990, il devient l'un des formats de musique numérique les plus répandus. Depuis 2017, tous les brevets du Fraunhofer Institute portant sur ce format sont arrivés à échéance ; il est donc désormais totalement libre.
### Sociabilité
Le format MP3 est très largement géré par les logiciels, streaming audio, matériels audiovisuels et autres baladeurs. Dès le début des années 2000, des réseaux d'échange sur Internet via des logiciels de partage de fichiers tels que Napster, ont beaucoup contribué à l'adoption de ce format par les consommateurs.
### Contenu
_Il intègre des données audio (LPCM) avec une profondeur d’échantillonnage de 4 à 32 bits et un nombre de canaux audio de 1 à 8. Les canaux peuvent être groupés comme dans le cas de la stéréo et des canaux 5.1 surround pour tirer parti de la corrélation intercanal pour augmenter la compression. Les profondeurs d’échantillonnage couramment utilisées sont 16 et 24 bits, à des fréquences d’échantillonnage de 44,1 kHz à 192 kHz et en stéréo._

_Le format FLAC permet d'embarquer un flux image fixe pour intégrer un visuel._
_### Organisme de maintenance et documentation de référence_
Le format est normalisé par le groupe [Moving Picture Experts Group](https://fr.wikipedia.org/wiki/Moving_Picture_Experts_Group) qui maintient les standards ISO/CEI 11172-311 (MPEG-1) et ISO/CEI 13818-3 (MPEG-2).

_La _British Library_ a réalisé une évaluation de ce format pour la préservation à long terme, accessible sur https://wiki.dpconline.org/images/3/34/MP3_Assessment_v1.0.pdf._
### Identifiants
|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q42591](https://www.wikidata.org/wiki/Q42591) pour le format    |
|   Bibliothèque du Congrès  |    [fdd000012](https://www.loc.gov/preservation/digital/formats/fdd/fdd000012.shtml)   |
| PRONOM        |   [fmt/134](https://www.nationalarchives.gov.uk/PRONOM/fmt/134)     |
### Caractéristiques techniques
_Ajouter la description de la methode de compression._

Les fichiers MP3 peuvent intégrer des mécanismes de gestion des droits numériques (DRM), notamment ceux diffusés par iTunes de 2003 à 2009.
### Outils
_La fondation Xiph.org développe également l’outil en ligne de commande [`flac`](https://xiph.org/flac/documentation_tools_flac.html) qui permet d'encoder et de décoder des flux FLAC à partir de WAVE, WAVE 64, RF64 et AIFF et de valider la structure du flux FLAC. La BnF recommande l'utilisation de cet outil pour l'encodage et le décodage de fichiers FLAC, dans sa version 1.2.1 (version à partir de laquelle l'outil gère l'option `--keep-foreign-metadata` qui permet de conserver les métadonnées du fichier d'origine) ou postérieure._

L'outil d'analyse et d'extraction de métadonnées techniques est [`MediaInfo`](https://mediaarea.net/fr/MediaInfo).
### Métadonnées internes
Le format MP3 permet d'embarquer des métadonnées internes aux formats [`ID3`](https://fr.wikipedia.org/wiki/ID3_(m%C3%A9tadonn%C3%A9es_MP3))
### Format de métadonnées de caractérisation
Le format MPEG-7 est le format de métadonnées techniques préféré par la BnF pour le format MP3. Il s'agit d'un des formats de sortie natif de l'outil [`MediaInfo`](https://mediaarea.net/fr/MediaInfo).