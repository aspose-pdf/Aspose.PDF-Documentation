---
title: Diviser le PDF à partir de la fin en C++
linktitle: Diviser le PDF à partir de la fin
type: docs
weight: 40
url: /fr/cpp/split-pdf-to-end/
description: Diviser le PDF à partir de la fin en C++ avec la facade PdfFileEditor dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Diviser le PDF à partir de la fin avec la facade PdfFileEditor
Abstract: Écrire les pages de la page 2 jusqu’à la fin dans un nouveau PDF.
---

Utiliser [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) pour cette tâche. Les exemples ci-dessous conservent le code C++ et les étapes de la documentation de référence d’API originaux.

## Diviser PDF à la fin

Écrire les pages de la page 2 jusqu’à la fin dans un nouveau PDF.

1. Créez [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Écrivez la plage de pages finale avec [PdfFileEditor::SplitToEnd()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/splittoend/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SplitPdfToEnd(String inputFile, String outputFile)
{
    auto pdfFileEditor = MakeObject<PdfFileEditor>();
    pdfFileEditor->SplitToEnd(inputFile, 2, outputFile);
}
}
```
