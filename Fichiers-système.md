# Liste de fichiers système ![Statut](https://img.shields.io/badge/-en_cours-yellow)

On décrit ici brièvement un ensemble de fichiers produits par les systèmes d'exploitation (par opposition aux utilisateurs) pour leur usage interne. Ces fichiers ont un statut ou une fonction particulière vis-à-vis du système. Ils s'agit de fichiers opaques, reconnaissables uniquement à leur nom, en ignorant totalement leur format et leur contenu. (En particulier les systèmes d'exploitation sont tout à fait légitimes à en changer la forme entre deux versions, sans en changer ni le nom ni la fonction.) Dans une perspective de préservation numérique, on souhaitera en général ignorer ces fichiers, à l'inverse de l'approche de l'informatique légale (_digital forensics_) qui y accordera de l'importance.

## Fichiers système Windows

### **[dD]esktop.ini**

Description : fichier texte de configuration d'un répertoire, permettant notamment de lui associer une icône ou une info-bulle.

QID : [Q4037242](https://www.wikidata.org/wiki/Q4037242)

### **Thumbs.db**

Description : fichiers de base de données stockant les vignettes des images d'un répertoire, permettant ainsi à l'explorateur Windows d'afficher plus rapidement un aperçu des images dans le répertoire.

Il est souvent plus aisé de les supprimer en passant par le terminal plutôt que par l'interface graphique. On pourra utiliser la ligne de commande suivante pour ce faire : `del /A:H Thumbs.db`.

QID : [Q930281](https://www.wikidata.org/wiki/Q930281)

PUID : [fmt/682](https://www.nationalarchives.gov.uk/PRONOM/fmt/682)

## Fichiers système macOS

### **.DS_Store** (Desktop Services Store)

Description : permet de mémoriser des attributs personnalisés du répertoire comme la présentation d'affichage des fichiers ou l'image des dossiers. Il est l'équivalent du fichier Desktop.ini sur les systèmes Windows

QID : [Q307271](https://www.wikidata.org/wiki/Q307271)

PUID : [fmt/394](https://www.nationalarchives.gov.uk/PRONOM/fmt/394)


## **Bridge sort**

Description : "L'extension de fichier BRIDGESORT est utilisée pour les fichiers générés par Adobe Bridge, un logiciel de gestion de données numériques développé par Adobe Systems Incorporated. Bridge est distribué dans le cadre d'Adobe Creative Suite.
Les fichiers BRIDGESORT sont utilisés par Adobe Bridge pour stocker les données d'indexation des fichiers image utilisées pour le tri. Les fichiers peuvent être triés selon diverses mesures telles que le nom de fichier, la date ou l'extension de fichier. BRIDGESORT est un fichier caché par défaut. La suppression du fichier BRIDGESORT rétablit le réglage par défaut de l'algorithme de tri et un nouveau BRIDGESORT est généré automatiquement au lancement d'Adobe Bridge"

Et : "Adobe Systems Incorporated a créé le fichier Adobe Bridge Cabinet (BRIDGESORT) pour la suite de logiciels Adobe Bridge CC. L'analyse des données de visiteurs montre que ces fichiers Adobe Bridge Cabinet sont typiquement visibles sur les machines d'utilisateurs Windows 10 en China. La plupart de ces utilisateurs utilisent le navigateur web Google Chrome"
Mixer les 2 descriptions ?

Informations absentes de Wikidata et Pronom, les 2 extraits sont issus de :  file-extension.org et https://www.fileviewpro.com/fr/file-extension-bridgesort/

Pas de numéro d'identification
 
## **Liens vers des listes de fichiers ignorés par les outils de backup**

* https://www.toptal.com/developers/gitignore/api/linux,macos,windows
* https://bombich.com/kb/ccc5/some-files-and-folders-are-automatically-excluded-from-backup-task
* https://support.crashplan.com/hc/en-us/articles/8864842960909-What-is-not-backing-up-CrashPlan-for-Small-Business-
