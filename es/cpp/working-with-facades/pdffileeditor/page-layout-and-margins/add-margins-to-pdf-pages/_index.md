---
title: Agregar márgenes a las páginas PDF en C++
linktitle: Agregar márgenes a las páginas PDF
type: docs
weight: 10
url: /es/cpp/add-margins-to-pdf-pages/
description: Agregar márgenes a las páginas PDF en C++ con la fachada PdfFileEditor en Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Agregar márgenes a las páginas PDF con la fachada PdfFileEditor
Abstract: Aplicar márgenes de 36 puntos en cada lado de las páginas 1 y 3.
---

Utilizar [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) para esta tarea. Los ejemplos a continuación conservan el código original en C++ y los pasos de la Referencia de API.

## Añadir márgenes a las páginas PDF

Aplicar márgenes de 36 puntos en cada lado de las páginas 1 y 3.

1. Cree [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Aplique márgenes de página con [PdfFileEditor::AddMargins()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/addmargins/).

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
