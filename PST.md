# Microsoft PST ![Statut](https://img.shields.io/badge/-validée-success)

## Description
Microsoft PST, ou « Personal folders file », est un format de messagerie électronique, enregistrant leur organisation en dossiers et leurs contenus associés (pièces jointes, mais aussi contacts, entrées d'agenda, tâches, etc.). Il dépend étroitement de son logiciel de création, Microsoft Office Outlook.

L'usage principal du format est de disposer d'une sauvegarde locale, éventuellement accessible hors ligne, de messageries.

Le format est documenté (**CPO-DOC**) mais propriétaire (**CPO-LIB**). Néanmoins, Microsoft le diffuse sous une licence relativement permissive : [Open Specification Promise](https://docs.microsoft.com/en-us/openspecs/dev_center/ms-devcentlp/1c24c7c8-28b0-4ce1-a47d-95fe1ff504bc). Sa faible transparence et sa dépendance à des outils propriétaires amènent la BnF à lui préférer [MBOX](MBOX) comme format de préservation, bien que ce dernier ait également des défauts.

## Sociabilité
Le format est très largement adopté par les particuliers et les administrations (**CPO-SOC**) du fait du caractère longtemps hégémonique du client de messagerie Outlook Express et du logiciel de serveur de messagerie Microsoft Exchange Server, qui restent aujourd'hui encore parmi les logiciels de leur type les plus utilisés (**CPO-OUT**).
## Versions
La variante du format créée par le pack Office dans sa version 1997-2002 repose sur un encodage de caractères ANSI ; depuis 2003, le format repose sur Unicode. En outre, la taille maximale des fichiers est différente entre les deux versions (2 Gio pour la version 1997-2002, 20 Go pour les versions 2003 et 2007, 50 Go à partir de la version 2010) grâce au passage d'une structure 32 bits à 64 bits.

Le format est mature mais toujours évolutif (**CPO-STA**) : au 1er janvier 2023, huit révisions majeures ont été réalisées depuis la version 1.0 de la spécification publiée en 2010.
## Contenu
Le texte des messages contenus dans un PST peut être encodé de trois manières différentes : en texte brut, en HTML ou en RTF. Il arrive que les outils autres que ceux de Microsoft ne les gèrent pas tous.

Le format PST peut embarquer tout type de fichier en pièce jointe. Une table des fichiers attachés permet de savoir aisément si chaque message en contient.

## Organisme de maintenance et documentation de référence
La société Microsoft reste l'organisation de maintenance du format et publie sa spécification ([version actuelle](https://learn.microsoft.com/en-us/openspecs/office_file_formats/ms-pst/141923d5-15ab-4ef1-a524-6dce75aae546), [version archivée](https://web.archive.org/web/20220924063046/https://msdn.microsoft.com/en-us/library/ff385210.aspx)).
## Identifiants
Extension : `.pst`.

Type MIME non officiel : `application/vnd.ms-outlook-pst`.

|  Registre   |   Identifiant    |
| :------------| :------------- |
| Wikidata   |     [Q29651120](https://www.wikidata.org/wiki/Q29651120) (famille de formats)<br/> [Q29651210](https://www.wikidata.org/wiki/Q29651210) (version 1997-2002) <br/>[Q29651228](https://www.wikidata.org/wiki/Q29651228) (version 2003-...)    |
|   Bibliothèque du Congrès  |    [fdd000377](https://www.loc.gov/preservation/digital/formats/fdd/fdd000377.shtml) (version 1997-2002)<br/>[fdd000378](https://www.loc.gov/preservation/digital/formats/fdd/fdd000378.shtml) (version 2003-...)   |
| PRONOM        |   [x-fmt/248](https://www.nationalarchives.gov.uk/PRONOM/x-fmt/248) (version 1997-2002)<br/>[x-fmt/249](https://www.nationalarchives.gov.uk/PRONOM/x-fmt/249) (version 2003-...) |
| Just Solve the File Format Problem      |   [Personal_Folder_File](http://fileformats.archiveteam.org/wiki/Personal_Folder_File)     |
## Caractéristiques techniques
Le format étant binaire et sa structure éclatée, sa **transparence** (CPO-TRA) et sa simplicité (**CPO-SIM**) sont limitées ; son utilisation est soumise à la disponibilité d'un logiciel adapté à sa restitution. En outre, le texte des messages peut être chiffré et un mot de passe peut être exigé pour lire le contenu du message. Toutefois, ce mot de passe étant enregistré sous forme d'une empreinte CRC-32 dans le fichier, cette protection est jugée faible (**CPO-PRO**).

Le format PST est autonome : il embarque l'ensemble des contenus nécessaires pour représenter une messagerie. Néanmoins, il arrive régulièrement que les fichiers PST soient accompagnés de fichiers PAB (_Personal Address Book_) qui contiennent séparément les contacts (**CPO-AUT**).

Les fichiers PST peuvent s'altérer, en particulier s’ils sont proches de leur taille maximale (**CPO-ROB**). Microsoft fournit avec Outlook Express un outil de réparation appelé scanpst.exe. La vérification d'intégrité de ces fichiers peut également être compromise par le fait que l'ouverture de ces fichiers par leur application de lecture les modifie systématiquement.

Conçu comme un format de sauvegarde local de données personnelles, il est généralement jugé inadapté aux usages professionnels. Son accès en lecture et écriture est en outre coûteux en ressources disque.

On notera également qu'il est impossible de lancer une analyse antivirus sur les fichiers PST à moins qu'ils soient ouverts dans une application Microsoft (Outlook ou Exchange).

## Métadonnées internes
L'en-tête du fichier comprend une déclaration du format et de sa version, permettant une identification aisée par l'ensemble des outils dédiés à cette tâche.

Chaque item contenu dans un PST comprend également un en-tête comprenant de nombreuses propriétés. Concernant les messages, outre les champs habituels de description visibles dans un client de messagerie, l'en-tête en comprend de nombreux autres décrivant l'historique de gestion du message dans le logiciel.

## Outils connus par la BnF
[Emailchemy](http://www.weirdkid.com/products/emailchemy/) est un outil de conversion largement utilisé et reconnu par la communauté de la préservation numérique. Il convertit les fichiers PST vers des formats de messagerie ouverts. Propriétaire également, l'outil [Aid4Mail](https://www.aid4mail.com/) présente des fonctionnalités similaires. La conversion vers [MBOX](MBOX) est aussi assurée par la bibliothèque [libpst](https://www.five-ten-sg.com/libpst/).

Des bibliothèques logicielles ont été développées pour manipuler des fichiers PST, notamment en Java ([java-libpst](https://github.com/rjohnsondev/java-libpst)) et en C ([libpff](https://github.com/libyal/libpff)). En outre, Microsoft avait développé en 2010 deux outils utiles pour la visualisation ([PST View Tool]()) et la manipulation du format ([PST File Format SDK](https://github.com/enrondata/microsoft-pst-sdk), en C#). Leur maintenance semble être interrompue.

Des initiatives lancées par la communauté de la préservation numérique prennent en charge le traitement de ce format :
* [RATOM, pour _Review, Appraisal, Triage of Mails_](https://ratom.web.unc.edu/) combine des outils d'évaluation et de tri de messages électroniques PST et [MBOX](MBOX).
* [Mailbag](https://archives.albany.edu/mailbag/) propose un formalisme d'empaquetage standard d'une messagerie conservée sous de multiples formats (PST est l'un d'eux) - faisant ainsi état de l'absence d'un format idéal de préservation des messageries, et un outil _open source_ pour produire des paquets conformes à la spécification. La spécification s'appuie sur le standard [BagIt](https://www.rfc-editor.org/rfc/rfc8493).

## Usage ou présence dans les collections de la BnF
La BnF ne conserve actuellement pas de messageries au format PST.