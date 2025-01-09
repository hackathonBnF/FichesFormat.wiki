# Fichiers système ![Statut](https://img.shields.io/badge/-en_cours-yellow)

On décrit ici brièvement un ensemble de fichiers produits par les systèmes d'exploitation (par opposition aux utilisateurs) pour leur usage interne. Ces fichiers ont un statut ou une fonction particulière vis-à-vis du système. Ils s'agit de fichiers opaques, reconnaissables uniquement à leur nom, en ignorant totalement leur format et leur contenu. (En particulier les systèmes d'exploitation sont tout à fait légitimes à en changer la forme entre deux versions, sans en changer ni le nom ni la fonction.) Dans une perspective de préservation numérique, on souhaitera en général ignorer ces fichiers, à l'inverse de l'approche de la criminalistique numérique (_digital forensics_) qui y accordera de l'importance.

Cette fiche décrit uniquement les fichiers produits par les systèmes d'exploitation ; on consultera [la fiche Fichiers spécifiques à une application](Fichiers‐applications) pour les fichiers techniques dits _sidecar_ produits par les applications pour leur bon fonctionnement.

Les fichiers et dossiers sont identifiés par leur nom ; il arrive que le nom intègre des parties variables, qui sont marquées dans les noms ci-dessous par le caractère joker "*", qui vaut 0 à n occurrences de n'importe quels caractères.

## Fichiers système Windows

### `[dD]esktop.ini`

Description : fichier texte de configuration d'un répertoire, permettant notamment de lui associer une icône ou une info-bulle.

QID : [Q4037242](https://www.wikidata.org/wiki/Q4037242)

### `Thumbs.db`

Description : fichiers de base de données stockant les vignettes des images d'un répertoire, permettant ainsi à l'explorateur Windows d'afficher plus rapidement un aperçu des images dans le répertoire.

Il est souvent plus aisé de les supprimer en passant par le terminal plutôt que par l'interface graphique. On pourra utiliser la ligne de commande suivante pour ce faire : `del /A:H Thumbs.db`.

QID : [Q930281](https://www.wikidata.org/wiki/Q930281)

PUID : [fmt/682](https://www.nationalarchives.gov.uk/PRONOM/fmt/682)

### `$Recycle.bin` / `RECYCLER`

Ces dossiers contiennent des données supprimées du système de fichiers.

### `System Volume Information`

Ce dossier contient des informations utiles à l'outil de restauration du système.

## Fichiers système macOS / OS X

Comme les autres systèmes basés sur [Unix](https://fr.wikipedia.org/wiki/Unix) (GNU/Linux, BSD, etc.), les systèmes macOS utilisent le caractère `.` en début de nom de fichier pour identifier un fichier ou un dossier caché. Ces derniers sont donc invisibles par défaut pour les utilisateurs de ces systèmes mais sont affichés par Windows.

Par ailleurs, les systèmes Apple créent, notamment sur des systèmes de fichiers autres que [HFS](https://fr.wikipedia.org/wiki/Hierarchical_File_System), un fichier caché nommé avec le nom du fichier principal précédé d'un point et d'un _underscore_. Il s'agit de _resource forks_ (données complémentaires) ou d'[attributs étendus](https://fr.wikipedia.org/wiki/Attributs_%C3%A9tendus) (métadonnées sur le fichier) à partir d'OS X. Le plus souvent, on peut les ignorer, mais il existe des cas où ils doivent être pris en compte (par exemple, [les anciens fichiers Quicktime stockaient l'atome `moov` dans un fichier distinct de type _resource fork_](https://preservation.tylerthorsted.com/2023/10/06/quicktime-moov/) et sans ce dernier, le fichier peut être illisible). Les systèmes Apple suppriment ces fichiers lorsque leur fichier maître est supprimé, mais ils peuvent subsister sans ce dernier si sa suppression a été faite sous un autre système d'exploitation. Une analyse forensique pourra également y trouver des informations intéressantes (pour un fichier téléchargé depuis le web, URL, date et outil de téléchargement - voir à ce sujet [ce billet](http://www.swiftforensics.com/2018/11/the-dot-underscore-file-format.html)).

### `.DS_Store` (Desktop Services Store)

Description : permet de mémoriser des attributs personnalisés du répertoire comme la présentation d'affichage des fichiers ou l'image des dossiers. Il est l'équivalent du fichier Desktop.ini sur les systèmes Windows

QID : [Q307271](https://www.wikidata.org/wiki/Q307271)

PUID : [fmt/394](https://www.nationalarchives.gov.uk/PRONOM/fmt/394)

### AppleDouble

Ces fichiers sont utilisés pour stocker des informations sur les fichiers lors d'opérations de copie et de déplacement.

Type MIME : `multipart/appledouble`

### `.Spotlight-V100`

Ces fichiers sont créés afin d'accélérer des recherches dans les dossiers avec le gestionnaire de fichiers Finder. Leur suppression ne pose pas de problème et ils ne contiennent pas d'information significative.

### `.apDisk`

Ces fichiers contiennent des informations spécifiques aux dossiers partagés. Ils peuvent également être ignorés / supprimés.

### `.TemporaryItems`

Ce fichier contient des données temporaires créées au moment de la copie / du déplacement de fichiers. Il peut être supprimé sans risque.

### `.Trash` / `.Trashes`

Ces dossiers contiennent des données supprimées du système de fichiers. 

## GNU/Linux

### `*~`

Tous les noms de fichiers qui se terminent par un tilde indiquent qu'il s'agit d'une copie de sauvegarde d'un autre fichier. Ces fichiers peuvent être supprimés sans risque si leur équivalent a été identifié et traité.

### `.fuse_hidden*`

Ces fichiers temporaires sont créés par tous les systèmes fondés sur Unix (GNU/Linux et macOS) lorsqu'un fichier est supprimé alors qu'un outil est encore en train de l'utiliser. Lorsque l'outil termine sa tâche, ce fichier temporaire est normalement supprimé, mais il peut arriver qu'il subsiste.

### `.directory`

Créés par le gestionnaire de fichier [Dolphin](https://en.wikipedia.org/wiki/Dolphin_(file_manager)), ces fichiers sont l'équivalent des fichiers `desktop.ini' pour Windows et `DS_Store` pour macOS : ils stockent les préférences utilisateurs d'affichage d'un dossier.

## **Sources : listes de fichiers ignorés par les outils de sauvegarde**

* https://www.toptal.com/developers/gitignore/api/linux,macos,windows
* https://bombich.com/kb/ccc5/some-files-and-folders-are-automatically-excluded-from-backup-task
* https://support.crashplan.com/hc/en-us/articles/8864842960909-What-is-not-backing-up-CrashPlan-for-Small-Business-
* https://web.archive.org/web/20160512030601/http://annoying-file-be-gone.snack.ws/faq.html