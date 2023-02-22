# Microsoft PST ![Statut](https://img.shields.io/badge/-en_cours-yellow)

## Description
Microsoft PST, ou « Personal folders file », est un format **propriétaire** (CPO-LIB) mais **documenté** (CPO-DOC) permettant d'enregistrer des messageries électroniques, leur organisation en dossiers et leurs contenus associés (pièces jointes, mais aussi contacts, entrées d'agenda, tâches, etc.). Il dépend étroitement de son logiciel de création, Microsoft Office Outlook.

L'usage principal du format est de disposer d'une sauvegarde locale, éventuellement accessible hors ligne, de messageries.
## Sociabilité
Le format est très largement adopté par les particuliers et les administrations (**CPO-SOC**) du fait du caractère longtemps hégémonique du client de messagerie Outlook Express et du logiciel de serveur de messagerie Microsoft Exchange Server, qui restent aujourd'hui encore parmi les logiciels de leur type les plus utilisés (**CPO-OUT**).
## Relations à d’autres formats
On précise ici
- si le format est une extension, une restriction ou s’inspire simplement d’un autre format ;
- si le format a des ancêtres et/ou des successeurs officiels.
## Versions
La variante du format créée par le pack Office dans sa version 1997-2002 repose sur un encodage de caractères ANSI ; depuis 2003, le format repose sur Unicode. En outre, la taille maximale des fichiers est différente entre les deux versions (de 2 Go pour la version 1997-2002, 20 Go pour les versions 2003 et 2007, 50 Go à partir de la version 2010).

Le format est mature mais toujours évolutif (**CPO-STA**) : au 1er janvier 2023, huit révisions majeures ont été réalisées depuis la version de 2010 (numérotée 1.0).
## Contenu / Conteneur
On détaille ici la nature des **contenus additionnels embarqués** (CPO-ADD) et leurs usages. La section en lien [Métadonnées internes](#Métadonnées) fournit plus de détails sur ce type de contenu précis.

Dans le cas d'un format conteneur, on précisera les formats ou les codecs embarqués des différents flux de données. Dans le cas d’un codec, on précisera dans quels conteneurs il peut être embarqué, et s’il existe un rapport particulier avec l’un d’eux.
## Organisme de maintenance et documentation de référence
La société Microsoft reste l'organisation de maintenance du format et publie sa spécification ([version actuelle](https://msdn.microsoft.com/en-us/library/ff385210.aspx), [version archivée](https://web.archive.org/web/20220924063046/https://msdn.microsoft.com/en-us/library/ff385210.aspx)).
## Identifiants
Extension : `.pst`.

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q29651120](https://www.wikidata.org/wiki/Q29651120) (famille de formats)<br/> [Q29651210](https://www.wikidata.org/wiki/Q29651210) (version 1997-2002) <br/>[Q29651228](https://www.wikidata.org/wiki/Q29651228) (version 2003-...)    |
|   Bibliothèque du Congrès  |    [fdd000377](https://www.loc.gov/preservation/digital/formats/fdd/fdd000377.shtml) (version 1997-2002)<br/>[fdd000378](https://www.loc.gov/preservation/digital/formats/fdd/fdd000378.shtml) (version 2003-...)   |
| PRONOM        |   [x-fmt/248](https://www.nationalarchives.gov.uk/PRONOM/x-fmt/248) (version 1997-2002)<br/>[x-fmt/249](https://www.nationalarchives.gov.uk/PRONOM/x-fmt/249) (version 2003-...) |
| Just Solve the File Format Problem      |   [Personal_Folder_File](http://fileformats.archiveteam.org/wiki/Personal_Folder_File)     |
## Caractéristiques techniques
Le format étant binaire, sa **transparence** (CPO-TRA) est limitée ; son utilisation est soumise à la disponibilité d'un logiciel adapté à sa restitution.

On décrira ici les caractéristiques techniques ayant un impact sur la durabilité des données, en particulier sur les critères de **compacité** (CPO-COM, notamment le ou les algorithme(s) de compression disponibles), **simplicité** (CPO-SIM), **mécanismes de protection** (CPO-PRO), **robustesse** (CPO-ROB), et **indépendance / autonomie** (CPO-AUT).
## Métadonnées internes
Lorsque le format peut embarquer des métadonnées internes, qu'elles soient descriptives, de provenance ou techniques, on signalera dans cette section le type d’information et le formalisme de ces métadonnées.
## Outils connus par la BnF
[Emailchemy](http://www.weirdkid.com/products/emailchemy/) est un outil de conversion largement utilisé et reconnu par la communauté de la préservation numérique. Il convertit les fichiers PST vers des formats de messagerie ouverts. Propriétaire également, l'outil [Aid4Mail](https://www.aid4mail.com/) présente des fonctionnalités similaires.

Des bibliothèques logicielles ont été développées pour manipuler des fichiers PST, notamment en [Java](https://github.com/rjohnsondev/java-libpst).
## Usage ou présence dans les collections de la BnF
Cette section décrit le ou les usage(s) majoritaire(s) du format à la BnF, et signale dans quels cas des fichiers de ce format ont intégré les collections de l'établissement.