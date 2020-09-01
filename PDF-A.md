PDF/A ![Statut](https://img.shields.io/badge/-en_cours-yellow)
=============

## Description
PDF/A est une déclinaison standardisée du format  de publication PDF destiné à préserver la mise en page du document. Il est utilisé pour conserver et échanger des documents numériques car les restrictions qu'il impose au format PDF visent à le rendre autonome. Pour une introduction à ce format et à ses usages, on pourra consulter le document : [_PDF/A l’essentiel 2.0 PDF pour l’archivage à long terme_](https://www.cines.fr/wp-content/uploads/2014/12/PDFA-L_Essentiell-2-1.pdf).

## Relations aux autres formats
PDF/A est directement basé sur le format [PDF](PDF).

## Versions

Date | Version PDF/A | Version PDF de base | Norme ISO
--------|--------|-------|-------
2005 | PDF/A-1 | PDF 1.4 | ISO [19005-1](https://www.iso.org/standard/38920.html)
2011 | PDF/A-2 | PDF 1.7 (ISO 32000-1) | ISO [19005-2](https://www.iso.org/standard/50655.html)
2012 | PDF/A-3 | PDF 1.7 (ISO 32000-1) | ISO [19005-3](https://www.iso.org/standard/57229.html)
À venir | PDF/A-4 | PDF 2.0 (ISO 32000-2) | ISO [19005-4](https://www.iso.org/standard/71832.html) en cours

## Contenu
Le PDF/A ne peut contenir que du texte ou des images à condition qu'elles ne soient pas compressées avec l'algorithme LZW.

Les formats audiovisuels ainsi que les interactions (Javascript, ...) sont interdits. Les polices doivent être incluses dans le fichier, et la présence de métadonnées au format XMP est obligatoire.
Enfin, le chiffrement est interdit.

Les contenus et fonctionnalités suivants sont introduits dans la version PDF/A-2 (ils étaient interdits dans la version PDF/A-1) :
- format d'image JPEG 2000 (introduit en PDF 1.5),
- gestion de la transparence,
- possibilité de signature au format [PAdES](https://fr.wikipedia.org/wiki/PAdES),
- possibilité d'inclure des fichiers PDF/A-2, pour permettre la création d'un unique fichier PDF/A-2 issu de plusieurs d'entre eux.

Apport de la version PDF/A-3 :
- possibilité d'inclure n'importe quel fichier, l'idée étant de pouvoir ajouter le fichier dans sa forme d'origine.

Du fait du caractère restrictif du PDF/A, le choix de la version à utiliser est directement lié au contenu que l'on cherche à porter. Une vérification après génération est donc fortement conseillée pour s'assurer qu'aucun élément n'a été supprimé ou mal représenté.

## Identifiants

Registre | PDF/A | PDF/A-1 | PDF/A-2 | PDF/A-3
--- | --- | --- | --- | --- 
Bibliothèque du Congrès	| [fdd000318](http://www.loc.gov/preservation/digital/formats/fdd/fdd000318.shtml) | [fdd000125](http://www.loc.gov/preservation/digital/formats/fdd/fdd000125.shtml) | [fdd000319](http://www.loc.gov/preservation/digital/formats/fdd/fdd000319.shtml) | [fdd000360](http://www.loc.gov/preservation/digital/formats/fdd/fdd000360.shtml) 
Wikidata | [Q1547957](https://wikidata.org/wiki/Q1547957) | [Q26541013](https://wikidata.org/wiki/Q26541013) (a)<br/> [Q26543628](https://wikidata.org/wiki/Q26543628) (b)| [Q26545877](https://wikidata.org/wiki/Q26545877) (a)<br/> [Q26547266](https://wikidata.org/wiki/Q26547266) (u)<br /> [Q26546575](https://wikidata.org/wiki/Q26546575) (b) | [Q26547917](https://wikidata.org/wiki/Q26547917) (a)<br/> [Q26549229](https://wikidata.org/wiki/Q26549229) (u)<br/> [Q26548590](https://wikidata.org/wiki/Q26548590) (b)
PRONOM | | [fmt/95](https://www.nationalarchives.gov.uk/pronom/fmt/95) (a)<br/> [fmt/354](https://www.nationalarchives.gov.uk/pronom/fmt/354) (b)| [fmt/476](https://www.nationalarchives.gov.uk/pronom/fmt/476) (a)<br/> [fmt/478](https://www.nationalarchives.gov.uk/pronom/fmt/478) (u)<br/> [fmt/477](https://www.nationalarchives.gov.uk/pronom/fmt/477) (b)| [fmt/479](https://www.nationalarchives.gov.uk/pronom/fmt/479) (a)<br/> [fmt/481](https://www.nationalarchives.gov.uk/pronom/fmt/481) (u)<br/> [fmt/480](https://www.nationalarchives.gov.uk/pronom/fmt/480) (b) 

Les variantes sont :
- « b » pour « basic » (correspond aux exigences minimales pour la reproduction de l'apparence visuelle de la mise en page),
- « a » pour « accessible », selon l'encodage (ajout d'exigences de structure pour permettre l'extraction du texte et l'accessibilité),
- « u » pour « unicode » (ajout à la variante « a » de l'exigence de disposer pour tout le texte d'un équivalent en Unicode).

## Caractéristiques techniques

## Documents de référence
Les formats PDF/A sont normalisés par l'ISO, voir le paragraphe _[Versions](#Versions)_

[Requête](https://w.wiki/LtE) sur Wikidata.

La _British Library_ a réalisé une évaluation de ce format pour la préservation à long terme, accessible sur https://wiki.dpconline.org/images/2/22/PDFA_Assessment_v1.0.pdf.

## Outils
Pour la production, les outils bureautiques (en particulier, Microsoft Word à partir de 2012, et LibreOffice Writer à partir de la version 6) sont en mesure de générer un PDF/A, moyennant une configuration lors de l'enregistrement.

L'outil de lecture Acrobat Reader sait détecter la présence de la déclaration du caractère 'A' du PDF (dans les métadonnées XMP), et le notifie par la présence d'une bannière.

* [veraPDF](https://verapdf.org/) est un outil **spécialement** conçu pour valider le PDF/A
* [Jhove](https://jhove.openpreservation.org/) permet une caractérisation du format et une détection du profil PDF/A
* [Tika](https://tika.apache.org/) permet une extraction des métadonnées techniques

## Format(s) de métadonnées techniques 
Format recommandé : [XMP](XMP)