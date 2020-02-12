## MPEG 1-2 Audio Layer III (MP3) ![Statut](https://img.shields.io/badge/-en_cours-yellow)
### Description
Le MPEG-1/2 Audio Layer III, plus connu sous son abréviation de MP3, est la spécification audio du standard MPEG-1/MPEG-2. Il s'agit d'un format ouvert de compression audio avec perte permettant une réduction importante de la taille du flux de données audio, tout en conservant une qualité de restitution couramment jugée acceptable, donnant le choix du débit selon le compromis taille-qualité souhaité. C'est aussi l'un des formats de musique numérique les plus répandus
### Sociabilité
Le format MP3 est très largement géré par les logiciels, streaming audio, matériels audiovisuels et autres baladeurs. Dès le début des années 2000, des réseaux d'échange sur Internet via des logiciels de partage de fichiers tels que Napster, ont beaucoup contribué à l'adoption de ce format par les consommateurs.

La norme ISO MPEG Audio avec ses deux couches de codage Layer I, Layer II (MUSICAM), Layer III (.MP3) fut achevée officiellement en 1992 et constitua la troisième partie de MPEG-1, le premier travail du groupe MPEG, groupe à l'origine de la norme internationale ISO/CEI 11172-311, publiée en 1993. Le travail sur l'audio MPEG se termina en 1994 et constitua la troisième partie de MPEG-2, la norme internationale ISO/CEI 13818-3, publiée pour la première fois en 1995.
### Contenu
_Il intègre des données audio (LPCM) avec une profondeur d’échantillonnage de 4 à 32 bits et un nombre de canaux audio de 1 à 8. Les canaux peuvent être groupés comme dans le cas de la stéréo et des canaux 5.1 surround pour tirer parti de la corrélation intercanal pour augmenter la compression. Les profondeurs d’échantillonnage couramment utilisées sont 16 et 24 bits, à des fréquences d’échantillonnage de 44,1 kHz à 192 kHz et en stéréo._

_Le format FLAC permet d'embarquer un flux image fixe pour intégrer un visuel._
_### Organisme de maintenance et documentation de référence_
_Le format FLAC est maintenu par la fondation à but non lucratif Xiph.org._
_Le site web officiel du format est https://xiph.org/flac/ (documentation accessible sur https://xiph.org/flac/format.html)._
_En outre, le projet [CELLAR](https://datatracker.ietf.org/wg/cellar/charter/) vise à normaliser un format audiovisuel utilisant Matroska comme format conteneur, FFV1 comme codec vidéo et FLAC comme codec audio._
_La _British Library_ a réalisé une évaluation de ce format pour la préservation à long terme, accessible sur https://wiki.dpconline.org/images/f/fe/FLAC_Assessment_v1.0.pdf._
### Identifiants
|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q42591](https://www.wikidata.org/wiki/Q42591) pour le format    |
|   Bibliothèque du Congrès  |    [fdd000012](https://www.loc.gov/preservation/digital/formats/fdd/fdd000012.shtml)   |
| PRONOM        |   [fmt/134](https://www.nationalarchives.gov.uk/PRONOM/fmt/134)     |
### Caractéristiques techniques
_La compression mise en œuvre par le codec FLAC permet de réduire de 30 à 70% la taille d'un flux LPCM. La réduction de taille est dépendante de la source : plus le signal est constitué d’ondes régulières (sons naturels), meilleure est la compression. Il s'agit d'une compression sans perte : si l'on encode un fichier WAVE en FLAC puis qu'on le décode à nouveau vers WAVE, le flux audio décodé est strictement équivalent (a la même empreinte numérique) que le fichier WAVE originel._

_*Note : afin de conserver les métadonnées RIFF d'origine dans le fichier FLAC, on veillera à employer l'option `--keep-foreign-metadata` à l'encodage et au décodage.*_
### Outils
_La fondation Xiph.org développe également l’outil en ligne de commande [`flac`](https://xiph.org/flac/documentation_tools_flac.html) qui permet d'encoder et de décoder des flux FLAC à partir de WAVE, WAVE 64, RF64 et AIFF et de valider la structure du flux FLAC. La BnF recommande l'utilisation de cet outil pour l'encodage et le décodage de fichiers FLAC, dans sa version 1.2.1 (version à partir de laquelle l'outil gère l'option `--keep-foreign-metadata` qui permet de conserver les métadonnées du fichier d'origine) ou postérieure._

L'outil d'analyse et d'extraction de métadonnées techniques est [`MediaInfo`](https://mediaarea.net/fr/MediaInfo).
### Métadonnées internes
_Le format MP3 permet d'embarquer des métadonnées internes aux formats Vorbis et ID3. L'outil [`metaflac`](https://xiph.org/flac/documentation_tools_metaflac.html) permet d'éditer ces métadonnées._
### Format de métadonnées de caractérisation
Le format MPEG-7 est le format de métadonnées techniques préféré par la BnF pour le format FLAC. Il s'agit d'un des formats de sortie natif de l'outil [`MediaInfo`](https://mediaarea.net/fr/MediaInfo).