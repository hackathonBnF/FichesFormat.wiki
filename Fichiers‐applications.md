# Fichiers d'applications à usage interne ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Fichiers partiellement téléchargés

Les navigateurs téléchargeant des fichiers volumineux les stockent sous forme de fichiers partiels. Ces fichiers sont habituellement supprimés à la fin du téléchargement. Leur nommage dépend du navigateur. **Dans certains cas**, il est possible d'exploiter les données, même tronquées (ainsi, un fichier MP3 partiellement téléchargé pourra être écouté).

* `*.part` (Firefox, etc.) ;
* `*.crdownload` (Chrome, Chromium, Edge) ;
* `*.download` (Safari).

## Applications de sauvegarde _cloud_

### iCloud

Si [iCloud](https://fr.wikipedia.org/wiki/ICloud), le service de sauvegarde _cloud_ d'Apple est activé, le système sauvegarde sur un _cloud_ un certain nombre de fichiers et les remplace par un fichier vide ayant le nom du fichier original avec une extension `.icloud`. Si l'utilisateur·ice tente d'accéder à un tel fichier sur son équipement Apple, le fichier est téléchargé depuis le _cloud_. Ces fichiers peuvent se retrouver sur des supports amovibles confiés aux institutions de conservation ; ils sont vides et donc inutiles mais signalent l'existence d'un fichier et son nom stocké sur le _cloud_. 

## Sauvegarde temporaire de fichiers en cours d'édition

Ces fichiers sont créés par les applications qui sont en cours de modification d'un fichier. Lorsque l'application est fermée normalement, les fichiers en question sont supprimés mais dans le cas contraire, ils peuvent subsister.

Il est parfois possible, à partir de ces fichiers, de restaurer une version complète du fichier. Néanmoins, la version de sauvegarde peut être antérieure à la dernière version du fichier. Il est donc nécessaire d'analyser la situation avant d'exclure ces fichiers.

* `[nom_du_fichier_maitre]~` (éditeurs de texte GNU/Linux) ;
* `*.bak` (nombreuses applications, voir [cette liste non exhaustive](https://en.wikipedia.org/wiki/Bak_file#Example_applications_using_.bak_files)) ;
* `.[nom_du_fichier_maitre].swp` ([VI](https://fr.wikipedia.org/wiki/Vi), [VIM](https://fr.wikipedia.org/wiki/Vim)) ;
* `*.wbk` (Microsoft Word) ;
* `*.asd` (Microsoft Word), pour _Auto Saved Document_ : ces fichiers de sauvegarde automatique réalisée par défaut toutes les dix minutes par Word sont des fichiers [ZIP](ZIP) contenant un fichier `WordDocument` à la racine, qui contient le contenu textuel du fichier. Word peut les rouvrir et récupérer le contenu du fichier [DOCX](DOCX) d'origine. Voir pour plus d'informations [cette page de la documentation Microsoft](https://support.microsoft.com/en-us/topic/how-word-creates-and-recovers-the-autorecover-files-a33ec235-9d68-cf62-e66a-6a740cf51821).

## Verrouillage de fichiers en cours d'édition

Lorsque certaines applications ouvrent des fichiers, elles créent des fichiers temporaires cachés stockant le nom de l'utilisateur·ice (_owner_) qui ouvre actuellement le fichier, ainsi éventuellement que quelques autres informations (date et heure par exemple). Ces fichiers permettent à l'application d'avertir un·e autre utilisateur·ice qui tenterait d'accéder au fichier que celui-ci est verrouillé car actuellement ouvert par quelqu'un d'autre. Ces fichiers sont normalement supprimés lorsque le fichier est fermé, mais ils subsistent souvent. Si le fichier maître est toujours présent dans le dossier et que l'on n'accorde pas d'importance à l'information de son accès ou de sa modification, ces fichiers peuvent être supprimés.

* `$~*` (logiciel du pack Microsoft Office) ;
* `.~lock.[nom_du_fichier_maitre]#` (LibreOfice).

## Capture One

Le logiciel d'édition de fichiers RAW [Capture One](https://fr.wikipedia.org/wiki/Capture_One) crée une arborescence dans le même dossier que les fichiers RAW pour stocker des fichiers nécessaires à son fonctionnement. L'arborescence est la suivante :
* CaptureOne
  * Cache
  * settingsXXX

Le dossier `Cache` contient des vignettes (fichiers `.cot`, où "t" signifie _thumbnail_) et des artefacts d'affichage (fichiers `.cof`, où "f" signifie _focus_ et `.cop`, où "p" signifie _preview_). Il peut être supprimé sans risque et sans perte d'information.

Le dossier `settingsXXX` (où XXX est un nombre) contient des fichiers `.cos` qui enregistrent, pour chaque fichier RAW, les opérations réalisées avec le logiciel (aucune opération d'édition dans Capture One ne modifie directement le fichier RAW). Dans une perspective d'analyse _forensics_ du processus créatif du photographe, ou afin de dériver un fichier finalisé conforme à la volonté du photographe à partir de fichiers bruts, ces fichiers de paramétrage peuvent avoir un intérêt.

(Source : https://support.captureone.com/hc/en-us/articles/360002862137-Session-Sidecar-files)

## **Bridge sort**

Description : "L'extension de fichier BRIDGESORT est utilisée pour les fichiers générés par Adobe Bridge, un logiciel de gestion de données numériques développé par Adobe Systems Incorporated. Bridge est distribué dans le cadre d'Adobe Creative Suite.
Les fichiers BRIDGESORT sont utilisés par Adobe Bridge pour stocker les données d'indexation des fichiers image utilisées pour le tri. Les fichiers peuvent être triés selon diverses mesures telles que le nom de fichier, la date ou l'extension de fichier. BRIDGESORT est un fichier caché par défaut. La suppression du fichier BRIDGESORT rétablit le réglage par défaut de l'algorithme de tri et un nouveau BRIDGESORT est généré automatiquement au lancement d'Adobe Bridge"

Et : "Adobe Systems Incorporated a créé le fichier Adobe Bridge Cabinet (BRIDGESORT) pour la suite de logiciels Adobe Bridge CC. L'analyse des données de visiteurs montre que ces fichiers Adobe Bridge Cabinet sont typiquement visibles sur les machines d'utilisateurs Windows 10 en China. La plupart de ces utilisateurs utilisent le navigateur web Google Chrome"
Mixer les 2 descriptions ?

Informations absentes de Wikidata et Pronom, les 2 extraits sont issus de :  file-extension.org et https://www.fileviewpro.com/fr/file-extension-bridgesort/

## Finale

_Exploiter la page http://www.finalemusic.fr/Finale2k14_Help/win/Content/Finale/Finale_File_Extensions.htm._