# WARC  ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description

Le format WARC est un format conteneur, utilisé principalement pour stocker les fichiers collectés sur le web au fur et à mesure qu’ils sont capturés par un robot. Il combine plusieurs ressources numériques, quelque soit leur format, dans un fichier d'archivage agrégé avec des informations de contexte. Il est utilisé à la BnF depuis le 13 octobre 2014. Il a été créé par la California Digital Library et Internet Archive. Les bibliothèques nationales d'[IIPC (Consortium pour la préservation d'internet)](http://netpreserve.org/) ont contribué à ce qu’il devienne un standard ISO. La première publication de la norme date de mai 2009.

## Sociabilité

Ce format est utilisé par les membres d'IIPC, réunissant une cinquantaine d'institutions et organismes autour de l'archivage du web. D'autres communautés utilisent également ce format tel que Rhizome, communauté consacrée aux arts numériques réunissant artistes et musées ou LOCKSS, sous les auspices de l'Université de Stanford, un réseau peer-to-peer qui développe et prend en charge un système open source permettant de collecter, de préserver et de fournir à leurs lecteurs un accès au matériel publié sur le web.

## Relations à d'autres formats

Le format WARC étend l'ancien format ARC pour mieux répondre aux besoins de collecte, de préservation, d'accès et d'échange des organisations d'archivage. Le format ARC a été créé par Internet Archive en 1996 pour archiver des copies de fichiers web. WARC permet de bien différencier les différents types d'enregistrement pour plus de structuration et de lisibilité, contrairement au format ARC.

## Versions

Le format WARC 1.0 a fait l'objet d'une révision en 2017 pour préciser l'utilisation de certaines informations. Outre le contenu principal actuellement enregistré, la révision prend en charge le contenu secondaire associé, comme les métadonnées attribuées, les événements de détection de doublons abrégés et les transformations ultérieures.

WARC 0.98 date de la norme lien vers iso
WARC 1.0 différence avec la 0.98 est la normalisation
WARC 1.1

## Contenu

Un fichier au format WARC est la concaténation d'un ou plusieurs enregistrements WARC. Un enregistrement WARC se compose d'un en-tête d'enregistrement (header) suivi d'un bloc de contenu d'enregistrement (payload) ; l'en-tête comporte des champs nommés obligatoires qui documentent la date, le type et la longueur de l'enregistrement et qui renseignent les échanges client serveur pour chaque ressource récoltée (fichier). Il existe huit types d'enregistrement WARC : « warcinfo »   « response » (réponse), « resource » (ressource) , « request » (demande), « metadata » (metadonnés) , « revisit » (revisiter), « conversion » et « continuation ». Les blocs de contenu d'un fichier WARC peuvent contenir des ressources de n'importe quel format sous forme binaire y compris les fichiers audiovisuels.


## Organisme de maintenance et documentation de référence

Le format WARC est normalisé à l’ISO depuis 2009, avec une révision en 2017 (ISO 28500:2017, Information et documentation – Format de fichier WARC).
La norme WARC, ainsi que le guide d’application de cette norme d'IIPC, proposent justement des moyens et des conseils pour stocker aussi les fichiers de métadonnées.

## Identifiants

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q7978505](https://www.wikidata.org/wiki/Q7978505)    |
|   Bibliothèque du Congrès  |    [fdd000236](http://www.loc.gov/preservation/digital/formats/fdd/fdd000236.shtml)   |
| PRONOM        |   WARC 1.0 [fmt/289](https://www.nationalarchives.gov.uk/pronom/fmt/289)<br />WARC 1.1 [fmt/1281](https://www.nationalarchives.gov.uk/pronom/fmt/1281)     |

## Caractéristiques techniques

La distribution des fichiers collectés au sein des fichiers W/ARC ne correspond à aucune logique documentaire. Le robot enregistre de façon aléatoire les fichiers capturés dans les différents fichiers W/ARC disponibles jusqu'à la taille limite atteinte (défini à 1 Go pour la BnF).
Le format est généralement gzippé. Chaque enregistrement est gzippé.


## Métadonnées internes

Le WARCinfo est un champ obligatoire.

Par ailleurs la communauté NetarchiveSuite, qui réunit une dizaine de pays autour de l'archivage du web, .
Les fichiers WARC étant des conteneurs capables de stocker n’importe quelle type de donnée – qu’il s’agisse de fichiers archivés en ligne, ou non –, les métadonnées produites pour décrire la collection ou le déroulement du crawl sont empaquetées également dans un fichier WARC dit de métadonnées. Ainsi un même format conteneur gère les données collectées et d'information et la collection de fichiers WARC se veut autosuffisante et ne fait appel à aucune donnée extérieure. 
 

## Outils connus par la BnF

Les outils de collecte suivants permettent de générer des WARC : Heritrix, Webrecorder. Mais il existe plusieurs outils existent aujourd'hui pour générer des WARC en dehors des robots de collecte comme Wget.
Les fichiers WARC sont lisibles par la Wayback machine et Pyton wayback, JWat tools et Jhove.


## Format de métadonnées de caractérisation

Afin de décrire les caractéristiques du conteneur WARC et d'agréger des informations sur les fichiers contenus (poids maximal et minimal, poids total, etc.) par format, la BnF a créé un format de métadonnées maison adapté à la description des fichiers conteneurs, [containerMD](http://bibnum.bnf.fr/containerMD-v1_1/index.html). Pour le moment limité à la description des fichiers ARC et WARC, il pourra être étendu à d'autres formats.

## Usage ou présence dans les collections de la BnF

Le format WARC est utilisé pour les données issues de l'archivage du web depuis 2014.
