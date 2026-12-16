---
title: Concatenar Dois Arquivos PDF em C++
linktitle: Concatenar Dois Arquivos PDF
type: docs
weight: 60
url: /pt/cpp/concatenate-two-files/
description: Concatenar Dois Arquivos PDF em C++ com a fachada PdfFileEditor no Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Concatenar Dois Arquivos PDF com a Fachada PdfFileEditor
Abstract: Concatenar firstInputFile e secondInputFile nessa ordem.
---

Use [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) para esta tarefa. Os exemplos abaixo mantêm o código C++ original e as etapas da Referência da API.

## Mesclar PDF documentos

Concatenar firstInputFile e secondInputFile nessa ordem.

1. Crie [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Mescle os arquivos de entrada com [PdfFileEditor::Concatenate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/concatenate/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void MergePdfDocuments(String firstInputFile, String secondInputFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    pdfEditor->Concatenate(MakeArray<String>({firstInputFile, secondInputFile}), outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
