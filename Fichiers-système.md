# Fichiers système ![Statut](https://img.shields.io/badge/-en_cours-yellow)

On décrit ici brièvement un ensemble de fichiers produits par les systèmes d'exploitation (par opposition aux utilisateurs) pour leur usage interne. Ces fichiers ont un statut ou une fonction particulière vis-à-vis du système. Ils doivent être identifiés par leur nom car les systèmes d'exploitation peuvent être amenés à en changer le format entre deux versions tout en en conservant le nom et la fonction. Dans une perspective de préservation numérique, on souhaitera en général ignorer ces fichiers, à l'inverse de l'approche de la criminalistique numérique (_digital forensics_) qui y accordera de l'importance.

Cette fiche décrit uniquement les fichiers produits par les systèmes d'exploitation ; on consultera [la fiche Fichiers spécifiques à une application](Fichiers‐applications) pour les fichiers techniques dits _sidecar_ produits par les applications pour leur bon fonctionnement.

Les fichiers et dossiers sont identifiés par leur nom ; il arrive que le nom intègre des parties variables, qui sont marquées dans les noms ci-dessous par le caractère joker "*", qui vaut 0 à n occurrences de n'importe quels caractères.

_Note : comme les autres systèmes basés sur [Unix](https://fr.wikipedia.org/wiki/Unix) (GNU/Linux, BSD, etc.), les systèmes macOS utilisent le caractère `.` en début de nom de fichier pour identifier un fichier ou un dossier caché. Ces derniers sont donc invisibles par défaut pour les utilisateurs de ces systèmes mais sont affichés par Windows. Il s'agit souvent, mais pas toujours, de fichiers générés par le système ou les applications._

## Fichiers de bases de données de vignettes (_thumbnails_)

### Windows

Le plus courant de ces fichiers est nommé `Thumbs.db` (QID : [Q930281](https://www.wikidata.org/wiki/Q930281), PUID : [fmt/682](https://www.nationalarchives.gov.uk/PRONOM/fmt/682)). Il s'agit d'un fichier de base de données stockant les vignettes des images d'un répertoire, permettant ainsi à l'explorateur Windows d'afficher plus rapidement un aperçu des images dans le répertoire.

Il est souvent plus aisé de les supprimer en passant par le terminal plutôt que par l'interface graphique. On pourra utiliser la ligne de commande suivante pour ce faire : `del /A:H Thumbs.db`.

On notera également que, sous la variante du système d'exploitation [Windows XP Édition Media Center](https://fr.wikipedia.org/wiki/Windows_XP_%C3%89dition_Media_Center), des fichiers `ehthumbs.db` sont créés pour stocker des vignettes de vidéos. Dans le même but, Windows Vista crée des fichiers `ehthumbs_vista.db`.

## Fichiers de configuration de l'affichage des répertoires

Il s'agit d'un fichier texte de configuration d'un répertoire, localisé à sa racine, permettant notamment de lui associer une icône ou une info-bulle, de configurer l'affichage des fichiers, etc. Ce fichier peut être ignoré/exclu.

* `[dD]esktop.ini` (Windows) (QID : [Q4037242](https://www.wikidata.org/wiki/Q4037242)) ;
* `.DS_Store` (Desktop Services Store) (macOS) (QID : [Q307271](https://www.wikidata.org/wiki/Q307271), PUID : [fmt/394](https://www.nationalarchives.gov.uk/PRONOM/fmt/394)) ;
* `.directory` (KDE/Dolphin).

## Dossiers de corbeille

* `$Recycle.bin` / `RECYCLER` (Windows) ;
* `.Trash` / `.Trashes` (macOS) ;
* `.Trash-*` (GNU/Linux) - où la partie qui suit le tiret correspond à l'identifiant de l'utilisateur·ice qui a supprimé le(s) fichier(s).

## Fichiers de sauvegarde temporaire de fichiers en cours d'édition

Ces fichiers sont créés par le système d'exploitation ou les applications qui sont en cours de modification d'un fichier. Il est donc possible, à partir de ces fichiers, de restaurer une version complète du fichier. Néanmoins, la version de sauvegarde peut être antérieure à la dernière version du fichier. Il est donc nécessaire d'analyser la situation avant d'exclure ces fichiers.

* `$~[nom_du_fichier_maitre]` (Windows) ;
* `[nom_du_fichier_maitre]~` (GNU/Linux).

## Fichiers temporaires liés à un fichier en cours de suppression

Ce fichier est créé lorsqu'on supprime un fichier en cours d'utilisation par une application. Lorsque l'outil termine sa tâche, ce fichier temporaire est normalement supprimé, mais il peut arriver qu'il subsiste.

* `.fuse_hidden*` (GNU/Linux et macOS) ;
* `.nfs[numéro en hexadécimal]`(système de fichiers [NFS](https://fr.wikipedia.org/wiki/Network_File_System)).

_L'utilité de ces fichiers m'échappe : peut-on en faire quelque chose ?_

## Fichiers de stockage de métadonnées

### _Resource forks_ (macOS)

Les systèmes macOS (jusqu'à Mac OS X exclu) stockaient les données dans deux _forks_, l'une contenant les données du fichier proprement dites (_data fork_), l'autre (_resource fork_) stockant un certain nombre de ressources dont des métadonnées comme le format de fichier et l'outil de création (_type/creator codes_). Lorsque ces données devaient être transférées sur d'autres systèmes de fichiers, il était nécessaire de transmettre les deux _forks_ ensemble. Plusieurs formats ont existé pour cela : [MacBinary](https://en.wikipedia.org/wiki/MacBinary), [BinHex](https://en.wikipedia.org/wiki/BinHex), les plus utilisés, mais également [AppleSingle](https://en.wikipedia.org/wiki/AppleSingle_and_AppleDouble_formats) (type MIME : `application/applefile`, PUID : [fmt/967](https://www.nationalarchives.gov.uk/PRONOM/fmt/967) et [fmt/968](https://www.nationalarchives.gov.uk/PRONOM/fmt/968)) et [AppleDouble](https://en.wikipedia.org/wiki/AppleSingle_and_AppleDouble_formats) (type MIME : `multipart/appledouble`, PUID : [fmt/966](https://www.nationalarchives.gov.uk/PRONOM/fmt/966) et [fmt/503](https://www.nationalarchives.gov.uk/PRONOM/fmt/503)), moins utilisés.

_Section en cours de réécriture - liens à terminer de lire : https://en.wikipedia.org/wiki/AppleSingle_and_AppleDouble_formats, https://www.iana.org/assignments/media-types/multipart/appledouble_

Dossier `.AppleDouble`

### Attributs étendus (macOS)

Les systèmes Apple créent, notamment sur des systèmes de fichiers autres que [HFS](https://fr.wikipedia.org/wiki/Hierarchical_File_System), un fichier caché nommé avec le nom du fichier principal précédé d'un point et d'un _underscore_. Il s'agit de _resource forks_ (données complémentaires) ou d'[attributs étendus](https://fr.wikipedia.org/wiki/Attributs_%C3%A9tendus) (métadonnées sur le fichier) à partir d'OS X. Le plus souvent, on peut les ignorer, mais il existe des cas où ils doivent être pris en compte (par exemple, [les anciens fichiers Quicktime stockaient l'atome `moov` dans un fichier distinct de type _resource fork_](https://preservation.tylerthorsted.com/2023/10/06/quicktime-moov/) et sans ce dernier, le fichier peut être illisible). Les systèmes Apple suppriment ces fichiers lorsque leur fichier maître est supprimé, mais ils peuvent subsister sans ce dernier si sa suppression a été faite sous un autre système d'exploitation. Une analyse forensique pourra également y trouver des informations intéressantes (pour un fichier téléchargé depuis le web, URL, date et outil de téléchargement - voir à ce sujet [ce billet](http://www.swiftforensics.com/2018/11/the-dot-underscore-file-format.html)).

### Flux de données alternatifs (_Alternate Data Streams_) (Windows)

Le système de fichiers [NTFS](https://fr.wikipedia.org/wiki/NTFS) permet de créer des [flux alternatifs](https://en.wikipedia.org/wiki/NTFS#Alternate_data_stream_(ADS)) à des fichiers. L'usage attendu était le même que celui des _resource forks_ mise en place sur les systèmes macOS antérieurs à OS X, mais, du fait du caractère presque invisible des données dans l'explorateur de fichiers, ces flux alternatifs ont été utilisés pour produire des logiciels malveillants. On peut néanmoins les afficher à l'aide de la commande `dir /R` dans l'invite de commande. Lors d'une copie vers un autre système de fichiers, ces données peuvent apparaître comme un fichier à part, nommé de la façon suivante : `[nom du fichier maître]:[attribut]`. De ce fait, il arrive que des fichiers `Thumbs.db:encryptable` apparaissent sur certains supports.

### `System Volume Information`

Ce dossier contient des informations utiles à l'outil de restauration du système.

### `.Spotlight-V100`

Ce fichier est créé afin d'accélérer des recherches dans les dossiers avec le gestionnaire de fichiers Finder. Sa suppression ne pose pas de problème et il ne contient pas d'information significative.

### `.apDisk`

Ce fichier contient des informations spécifiques aux dossiers partagés. Il peut également être ignoré / supprimé.

### `.TemporaryItems`

Ce fichier contient des données temporaires créées au moment de la copie / du déplacement de fichiers. Il peut être supprimé sans risque.

## Sources : listes de fichiers ignorés par les outils de sauvegarde

* https://www.toptal.com/developers/gitignore/api/linux,macos,windows
* https://bombich.com/kb/ccc5/some-files-and-folders-are-automatically-excluded-from-backup-task
* https://support.crashplan.com/hc/en-us/articles/8864842960909-What-is-not-backing-up-CrashPlan-for-Small-Business-
* https://web.archive.org/web/20160512030601/http://annoying-file-be-gone.snack.ws/faq.html