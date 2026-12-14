---
title: Gérer les métadonnées XMP PDF en C++
linktitle: Classe PdfXmpMetadata
type: docs
weight: 130
url: /fr/cpp/pdfxmpmetadata-class/
description: Ajouter, mettre à jour, supprimer et lire les propriétés XMP, ainsi que déclarer un espace de noms de métadonnées personnalisé à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Lire et personnaliser les propriétés XMP PDF en C++
Abstract: Utiliser PdfXmpMetadata pour écrire des propriétés XMP standard et personnalisées, et déclarer un espace de noms. Un exemple associé permet de lire les propriétés attendues et de générer un rapport textuel.
---

Utiliser [PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/) pour ajouter, mettre à jour, supprimer et lire les propriétés XMP, ainsi que déclarer un espace de noms de métadonnées personnalisé.

L'exemple de lecture suppose que les clés standard et personnalisées écrites par AddXmpMetadata sont présentes. Son fichier de sortie est un rapport texte plutôt qu'un PDF modifié.

Les extraits sont des fonctions d'exemple indépendantes, accompagnées de leurs inclusions SDK et de leurs espaces de noms d'exemple. Configurez le Aspose.PDF for C++, fournissez les ressources d'entrée référencées par l'exemple, et choisissez des chemins de sortie accessibles en écriture. Les exemples conservent les noms de champs source, les index de pages, les coordonnées et les options.

## Workflows PdfXmpMetadata

- [Ajouter des métadonnées XMP](#add-xmp-metadata)
- [Récupérer des métadonnées XMP](#get-xmp-metadata)

## Ajouter des métadonnées XMP {#add-xmp-metadata}

Définir les horodatages standards et l'outil créateur, supprimer ModifyDate, et enregistrer ainsi que mettre à jour une propriété personnalisée.

1. Créez [PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/).
1. Liez l'entrée PDF avec [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Ajoutez la propriété XMP avec [PdfXmpMetadata::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/add/).
1. Supprimez la propriété XMP avec [PdfXmpMetadata::Remove()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/remove/).
1. Enregistrer l'espace de noms personnalisé avec [PdfXmpMetadata::RegisterNamespaceURI()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/registernamespaceuri/).
1. Mettre à jour la valeur des métadonnées avec [PdfXmpMetadata::idx_set()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/idx_set/).
1. Enregistrez le PDF résultant avec [PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>
#include <Aspose.PDF.Cpp/Facades/DefaultMetadataProperties.h>
#include <Aspose.PDF.Cpp/Facades/PdfXmpMetadata.h>
#include <system/date_time_offset.h>
#include <system/string.h>

namespace Facades::Examples::PDF_XmpMetaData
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void AddXmpMetadata(String inputFile, String outputFile)
	{
		auto xmp = MakeObject<PdfXmpMetadata>();
		xmp->BindPdf(inputFile);
		auto timestamp = MakeObject<XmpValue>(DateTimeOffset::get_UtcNow().ToString(u"o"));
		xmp->Add(DefaultMetadataProperties::CreateDate, timestamp);
		xmp->Add(DefaultMetadataProperties::MetadataDate, timestamp);
		xmp->Add(DefaultMetadataProperties::CreatorTool, MakeObject<XmpValue>(u"Creator tool name"));
		xmp->Remove(DefaultMetadataProperties::ModifyDate);
		xmp->RegisterNamespaceURI(u"customNamespace", u"http://www.customNameSpaces.com/ns/");
		xmp->Add(u"customNamespace:UserPropertyName", MakeObject<XmpValue>(u"UserPropertyValue"));
		xmp->idx_set(u"customNamespace:UserPropertyName", MakeObject<XmpValue>(u"UserPropertyValue2"));
		xmp->Save(outputFile);
	}
}
```

## Récupérer les métadonnées XMP {#get-xmp-metadata}

Lire les clés XMP standard et personnalisées attendues, les afficher, et générer un rapport texte.

1. Créez [PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/).
1. Liez l’entrée PDF avec [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Lisez la valeur des métadonnées avec [PdfXmpMetadata::idx_get()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/idx_get/).
1. Écrivez les valeurs collectées dans le fichier texte de sortie.

```cpp
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>
#include <Aspose.PDF.Cpp/Facades/DefaultMetadataProperties.h>
#include <Aspose.PDF.Cpp/Facades/PdfXmpMetadata.h>
#include <iostream>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_XmpMetaData
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetXmpMetadata(String inputFile, String outputFile)
{
    auto xmp = MakeObject<PdfXmpMetadata>();
    xmp->BindPdf(inputFile);
    String report;
    for (auto key : {DefaultMetadataProperties::CreateDate, DefaultMetadataProperties::MetadataDate,
                     DefaultMetadataProperties::CreatorTool})
        report += xmp->idx_get(key)->ToString() + u"\n";
    report += xmp->idx_get(u"customNamespace:UserPropertyName")->ToString() + u"\n";
    std::cout << report << std::endl;
    System::IO::File::WriteAllText(outputFile, report);
}
}
```
