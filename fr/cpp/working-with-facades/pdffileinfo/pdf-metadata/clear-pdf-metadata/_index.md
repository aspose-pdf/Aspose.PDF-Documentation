---
title: Effacer les métadonnées PDF en C++
linktitle: Effacer les métadonnées PDF
type: docs
weight: 10
url: /fr/cpp/clear-pdf-metadata/
description: Effacer les métadonnées PDF en C++ à l’aide de la facade PdfFileInfo dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Effacer les métadonnées PDF à l’aide de la facade PdfFileInfo
Abstract: Effacer les informations du document, enregistrer la sortie et fermer PdfFileInfo.
---

Utiliser [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) pour cette tâche. Les exemples ci-dessous conservent le code C++ original et les étapes de la référence API.

## Effacer les métadonnées PDF

Effacer les informations du document, enregistrer la sortie et fermer PdfFileInfo.

1. Créez [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) avec le chemin d'accès PDF d'entrée.
1. Effacer les informations du document avec [PdfFileInfo::ClearInfo()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/clearinfo/).
1. Enregistrez le PDF résultant avec [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Save()`.
1. Fermez la facade avec [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileInfo
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void ClearPdfMetadata(String inputFile, String outputFile)
	{
		auto pdfInfo = MakeObject<PdfFileInfo>(inputFile);
		pdfInfo->ClearInfo();
		pdfInfo->Save(outputFile);
		pdfInfo->Close();
	}
}
```
