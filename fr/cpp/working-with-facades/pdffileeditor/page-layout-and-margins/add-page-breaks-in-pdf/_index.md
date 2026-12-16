---
title: Ajouter des sauts de page dans PDF en C++
linktitle: Ajouter des sauts de page dans PDF
type: docs
weight: 20
url: /fr/cpp/add-page-breaks-in-pdf/
description: Ajouter des sauts de page dans PDF en C++ à l’aide de la façade PdfFileEditor dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ajouter des sauts de page dans PDF à l’aide de la façade PdfFileEditor
Abstract: Insérer un saut de page à la page 1 à l’emplacement spécifié par 400.
---

Utiliser [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) pour cette tâche. Les exemples ci-dessous conservent le code C++ original et les étapes de la référence de l’API.

## Ajouter des sauts de page dans PDF

Insérer un saut de page à la page 1 à l’emplacement spécifié par 400.

1. Créez [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Insérez le saut de page avec [PdfFileEditor::AddPageBreak()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/addpagebreak/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddPageBreaksInPdf(String inputFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    pdfEditor->AddPageBreak(
        inputFile, outputFile,
        MakeArray<SharedPtr<PdfFileEditor::PageBreak>>({MakeObject<PdfFileEditor::PageBreak>(1, 400)}));
}
}
```
