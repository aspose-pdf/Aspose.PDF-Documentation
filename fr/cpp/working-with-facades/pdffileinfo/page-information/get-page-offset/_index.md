---
title: Obtenir le décalage de la page en C++
linktitle: Obtenir le décalage de la page
type: docs
weight: 20
url: /fr/cpp/get-page-offset/
description: Obtenir le décalage de la page en C++ à l’aide de la façade PdfFileInfo dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Obtenir le décalage de la page avec la façade PdfFileInfo
Abstract: Afficher les décalages X et Y de la page 1 en pouces.
---

Utiliser [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) pour cette tâche. Les exemples ci-dessous conservent le code C++ et les étapes de la documentation de référence d’origine.

## Obtenir les décalages de page

Afficher les décalages X et Y de la page 1 en pouces.

1. Créez [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) avec le chemin d’accès PDF fourni.
1. Lisez le décalage X avec [PdfFileInfo::GetPageXOffset()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpagexoffset/).
1. Lisez le décalage Y avec [PdfFileInfo::GetPageYOffset()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpageyoffset/).
1. Fermez la façade avec [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()`.
1. Affichez les résultats ou les messages diagnostiques indiqués dans l’exemple.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_FileInfo
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void GetPageOffsets(String inputFile)
	{
		auto pdfInfo = MakeObject<PdfFileInfo>(inputFile);
		std::cout << "Page X Offset: " << (pdfInfo->GetPageXOffset(1) / 72.0) << " inches" << std::endl;
		std::cout << "Page Y Offset: " << (pdfInfo->GetPageYOffset(1) / 72.0) << " inches" << std::endl;
		pdfInfo->Close();
	}
}
```
