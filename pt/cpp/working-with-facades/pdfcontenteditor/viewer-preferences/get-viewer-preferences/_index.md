---
title: Obter Preferências do Visualizador PDF em C++
linktitle: Obter Preferências do Visualizador PDF
type: docs
weight: 20
url: /pt/cpp/get-viewer-preferences/
description: Obter Preferências do Visualizador PDF em C++ com a fachada PdfContentEditor em Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Obter Preferências do Visualizador PDF com a Fachada PdfContentEditor
Abstract: Imprimir os sinalizadores de preferência do visualizador atuais.
---

Use [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) para esta tarefa. Os exemplos abaixo mantêm o código C++ original e as etapas de Referência de API.

## Obter as preferências do visualizador

Imprimir os sinalizadores de preferência do visualizador atuais.

1. Crie [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Vincule a entrada PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Leia as bandeiras do visualizador com [PdfContentEditor::GetViewerPreference()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/getviewerpreference/).
1. Imprima os resultados ou mensagens de diagnóstico mostrados no exemplo.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetViewerPreferences(String inputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    std::cout << "Current viewer preference: " << editor->GetViewerPreference() << std::endl;
}
} // namespace Facades::Examples::PDF_ContentEditor
```
