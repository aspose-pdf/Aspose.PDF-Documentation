---
title: Adicionar Margens às Páginas do PDF em C++
linktitle: Adicionar Margens às Páginas do PDF
type: docs
weight: 10
url: /pt/cpp/add-margins-to-pdf-pages/
description: Adicionar Margens às Páginas do PDF em C++ com a fachada PdfFileEditor no Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Adicionar Margens às Páginas do PDF com a Fachada PdfFileEditor
Abstract: Aplicar margens de 36 pontos em cada lado das páginas 1 e 3.
---

Utilize [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) para esta tarefa. Os exemplos a seguir mantêm o código C++ original e as etapas da Referência da API.

## Adicionar margens às páginas do PDF

Aplicar margens de 36 pontos em cada lado das páginas 1 e 3.

1. Crie [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Aplique margens de página com [PdfFileEditor::AddMargins()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/addmargins/).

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
} // namespace  Facades::Examples::PDF_FileEditor
```
