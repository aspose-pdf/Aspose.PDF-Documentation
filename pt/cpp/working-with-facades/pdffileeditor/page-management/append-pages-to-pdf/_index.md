---
title: Adicionar Páginas ao PDF em C++
linktitle: Adicionar Páginas ao PDF
type: docs
weight: 10
url: /pt/cpp/append-pages-to-pdf/
description: Adicionar Páginas ao PDF em C++ com a fachada PdfFileEditor no Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Adicionar Páginas ao PDF com a Fachada PdfFileEditor
Abstract: Adicionar a página 1 do arquivo de exemplo (sampleFile) ao arquivo de entrada (inputFile).
---

Utilize [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) para esta tarefa. Os exemplos abaixo mantêm o código original em C++ e as etapas de referência da API.

## Adicionar páginas ao PDF

Adicionar a página 1 do arquivo de exemplo (sampleFile) ao arquivo de entrada (inputFile).

1. Crie [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Adicione páginas com [PdfFileEditor::Append()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/append/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AppendPagesToPdf(String inputFile, String sampleFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    pdfEditor->Append(inputFile, MakeArray<String>({sampleFile}), 1, 1, outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
