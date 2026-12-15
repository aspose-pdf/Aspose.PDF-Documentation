---
title: Travailler avec les métadonnées de fichiers PDF en C++
linktitle: Métadonnées des fichiers PDF
type: docs
weight: 200
url: /fr/cpp/pdf-file-metadata/
description: Lire et mettre à jour les informations des documents PDF, enregistrer les préfixes d’espaces de noms XMP et définir les valeurs XMP à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Obtenir et définir les propriétés des documents PDF et les métadonnées XMP en C++
Abstract: Découvrez comment lire et mettre à jour les champs d’information PDF tels que l’auteur, le titre, les mots-clés, les dates et autres, à l’aide d’Aspose.PDF for C++++. Les exemples enregistrent également un préfixe d’espace de noms XMP et ajoutent des valeurs de timestamp et de chaîne de caractères via XmpValue.
---

Cette page présente les quatre exemples fournis pour la lecture des informations de fichier, l’enregistrement d’un préfixe d’espace de noms XMP, la mise à jour des propriétés standard et l’ajout de valeurs XMP.

Utilisez [DocumentInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/documentinfo/) pour les champs tels que l’auteur, le titre, le sujet, les mots-clés et les dates. Utilisez [Metadata](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) pour les propriétés XMP et encapsulez les valeurs C++ dans [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/).

Configurez votre projet afin d’inclure et de lier Aspose.PDF for C++, fournissez un PDF en entrée et créez les répertoires de sortie avant d’exécuter les exemples. Les extraits de code omettent l’inclusion spécifique au projet pdf-file-metadata.h. La fonction de lecture affiche les informations sans enregistrer de fichier ; chaque fonction d’écriture accepte son propre chemin de sortie.

## Obtenir des informations sur le fichier PDF

Lire les informations standard du document et afficher les valeurs sans modifier le PDF.

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Accédez à ses [DocumentInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/documentinfo/) via get_Info().
1. Lisez Author, CreationDate, Keywords, ModDate, Subject et Title.
1. Affichez les valeurs dans la console.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocumentInfo.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: GetPdfFileInformation(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto docInfo = document->get_Info();

    std::cout << "Author: " << docInfo->get_Author() << std::endl;
    std::cout << "Creation Date: " << docInfo->get_CreationDate().ToString() << std::endl;
    std::cout << "Keywords: " << docInfo->get_Keywords() << std::endl;
    std::cout << "Modify Date: " << docInfo->get_ModDate().ToString() << std::endl;
    std::cout << "Subject: " << docInfo->get_Subject() << std::endl;
    std::cout << "Title: " << docInfo->get_Title() << std::endl;
}
```

## Définir les métadonnées XMP avec un préfixe d’espace de noms.

Enregistrer le préfixe xmp pour l’espace de noms Adobe XMP et ajouter un horodatage de modification.

1. Ouvrez le fichier PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Accédez à [Metadata](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) et appeler [RegisterNamespaceUri()](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) avec le préfixe xmp et l’URI de l’espace de noms.
1. Obtenez le [DateTimeOffset](https://reference.aspose.com/pdf/cpp/system/datetimeoffset/) actuel et formatez-le avec le format de ronde o.
1. Entourez l’horodatage formaté par [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/) et appelez [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) pour xmp:ModifyDate.
1. Enregistrez le PDF mis à jour à l’aide de [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <iostream>
#include <system/date_time_offset.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Metadata.h>
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: SetPrefixMetadata(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Metadata()->RegisterNamespaceUri(u"xmp", u"http://ns.adobe.com/xap/1.0/");
    document->get_Metadata()->Add(u"xmp:ModifyDate", MakeObject<XmpValue>(DateTimeOffset::get_Now().ToString(u"o")));
    document->Save(outputFile);

    std::cout << "Prefix metadata saved to " << outputFile << std::endl;
}
```

## Définir les informations de fichier PDF

Mettez à jour les champs d’informations du document et enregistrez un PDF de sortie distinct.

L’exemple attribue l’heure actuelle à la fois à CreationDate et ModDate, remplaçant toute date de création existante. Adaptez ces attributions si vous devez conserver la date d’origine.

1. Ouvrez le PDF d'entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et accéder à ses [DocumentInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/documentinfo/).
1. Obtenez l'heure actuelle avec [DateTime::get_Now()](https://reference.aspose.com/pdf/cpp/system/datetime/).
1. Définissez les valeurs de Author (Auteur), CreationDate (Date de création), Keywords (Mots-clés), ModDate (Date de modification), Subject (Sujet) et Title (Titre).
1. Définissez Producer (Producteur) et Creator (Auteur).
1. Enregistrez le PDF avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) et afficher le chemin de sortie.

```cpp
#include <iostream>
#include <system/date_time.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocumentInfo.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: SetFileInformation(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto docInfo = document->get_Info();
    auto now = DateTime::get_Now();

    docInfo->set_Author(u"Aspose");
    docInfo->set_CreationDate(now);
    docInfo->set_Keywords(u"Aspose.Pdf, DOM, API");
    docInfo->set_ModDate(now);
    docInfo->set_Subject(u"PDF Information");
    docInfo->set_Title(u"Setting PDF Document Information");
    docInfo->set_Producer(u"Custom producer");
    docInfo->set_Creator(u"Custom creator");
    document->Save(outputFile);

    std::cout << "File information saved to " << outputFile << std::endl;
}
```

## Définir les valeurs des propriétés XMP

Ajoutez la date de création de l’échantillon, le surnom et la propriété personnalisée aux métadonnées PDF.

L’exemple conserve le nom xmp:CustomProperty fourni. Considérez-le comme des données d’application d’échantillon plutôt que comme une propriété XMP standard.

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)..
1. Accédez à [Metadata](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) via get_Metadata().
1. Entourez la chaîne de round-trip actuelle de [DateTimeOffset](https://reference.aspose.com/pdf/cpp/system/datetimeoffset/) avec [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/) et ajoutez xmp:CreateDate.
1. Ajoutez xmp:Nickname et xmp:CustomProperty à l’aide de chaînes [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/).
1. Enregistrez le PDF mis à jour avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) et imprimer le chemin de sortie.

```cpp
#include <iostream>
#include <system/date_time_offset.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Metadata.h>
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: SetXmpMetadata(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Metadata()->Add(u"xmp:CreateDate", MakeObject<XmpValue>(DateTimeOffset::get_Now().ToString(u"o")));
    document->get_Metadata()->Add(u"xmp:Nickname", MakeObject<XmpValue>(u"Nickname"));
    document->get_Metadata()->Add(u"xmp:CustomProperty", MakeObject<XmpValue>(u"Custom Value"));
    document->Save(outputFile);

    std::cout << "XMP metadata saved to " << outputFile << std::endl;
}
```
