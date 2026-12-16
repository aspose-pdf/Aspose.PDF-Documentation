---
title: Ajouter des marges aux pages PDF en C++
linktitle: Ajouter des marges aux pages PDF
type: docs
weight: 10
url: /fr/cpp/add-margins-to-pdf-pages/
description: Ajouter des marges aux pages PDF en C++ à l’aide de la facade PdfFileEditor dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ajouter des marges aux pages PDF avec la facade PdfFileEditor
Abstract: Appliquer des marges de 36 points sur chaque côté des pages 1 et 3.
---

Utiliser [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) pour cette tâche. Les exemples ci-dessous conservent le code C++ et les étapes de la documentation de référence d’API originaux.

## Ajouter des marges aux pages PDF

Appliquer des marges de 36 points sur chaque côté des pages 1 et 3.

1. Créez [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Appliquez les marges de page avec [PdfFileEditor::AddMargins()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/addmargins/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileEditor
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void AddMarginsToPdfPages(String inputFile, String outputFile)
	{
		auto pdfEditor = MakeObject<PdfFileEditor>();
		pdfEditor->AddMargins(inputFile, outputFile, MakeArray<int32_t>({ 1, 3 }), 36, 36, 36, 36);
	}
}
```
