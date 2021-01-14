# XML-tdmNum ![Statut](https://img.shields.io/badge/-validée-success)

## Description
Le format tdmNum est utilisé par la BnF pour la transcription des tables et index présents dans les ouvrages numérisés. Cette transcription reproduit la structure logique des contenus, identifie les intitulés des entrées ainsi que leurs liens vers le corps des ouvrages. Elle permet également de repérer les entités (personne, toponyme, organisation) éventuellement nommées dans les intitulés. 

## Sociabilité
Ce format n'est utilisé que dans le contexte des activités de numérisation de la BnF et de ses partenaires. Pour ces derniers, le respect de ce format garantit que leurs tables et index seront intégrés dans la chaîne d'entrée de documents numériques de la BnF et valorisés dans Gallica.

## Relations à d’autres formats
Le format tdmNum est une restriction du format [TEI](https://tei-c.org/), lui-même schéma de données structurées en XML. La sémantique du jeu de balises utilisé est décrite dans le référentiel de numérisation (voir ci-après).

## Versions
Seule la version 1.1 du format tdmNum est utilisée.

## Organisme de maintenance et documentation de référence
Le format est maintenu par la BnF, diffusé sur le site [bibnum.bnf](http://bibnum.bnf.fr/tdmNum/) et décrit dans un des [référentiels](https://www.bnf.fr/fr/les-referentiels-de-numerisation-de-la-bnf) de numérisation de la BnF, [Traitement des tables](https://www.bnf.fr/fr/les-referentiels-de-numerisation-de-la-bnf#bnf-traitement-des-tables).

## Identifiants
Ce format local n'a pas reçu d'identifiant international.

## Métadonnées internes
Le format tdmNum n'embarque pas de métadonnées internes, si ce n'est l'identifiant du document numérique Gallica dont il décrit la table des matières ou l'index. 

## Outils
La validation du format est réalisée par le moyen d'un [schéma XSD](http://bibnum.bnf.fr/ns/tdmNum.xsd).

La caractérisation de tdmNum, comme des autres formats XML, est réalisée par l'outil [`Jhove`](https://openpreservation.org/products/jhove/).
## Format(s) de métadonnées de caractérisation
Comme tout format textuel, les fichiers au format tdmNum sont décrits techniquement par la BnF à l'aide du schéma [textMD](https://www.loc.gov/standards/textMD/).

## Usage ou présence dans les collections de la BnF
Ce format est en usage dans le cadre des marchés et programmes de numérisation de la BnF. Il sert à transcrire les tables et index des ouvrages numérisés ainsi que les plages des enregistrements sonores. 

La fonctionnalité de navigation au sein des documents  de Gallica ([ouvrage](https://gallica.bnf.fr/ark:/12148/bpt6k5421215z/f340.item), [son](https://gallica.bnf.fr/ark:/12148/bpt6k10802855)) utilise les transcriptions produites selon ce format. 
