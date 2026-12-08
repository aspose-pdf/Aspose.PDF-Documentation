---
title: Supprimer les pièces jointes en C++
linktitle: Supprimer les pièces jointes
type: docs
weight: 50
url: /fr/cpp/remove-attachments/
description: Supprimer les pièces jointes en C++ à l’aide de la facade PdfContentEditor dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Supprimer les pièces jointes avec la facade PdfContentEditor
Abstract: Supprimer les pièces jointes du document.
---

Utilisez [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) pour cette tâche. Les exemples ci-dessous conservent le code C++ original et les étapes de la référence de l’API.

## Supprimer les pièces jointes

Supprimer les pièces jointes du document.

1. Créez [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Supprimez les pièces jointes de documents avec [PdfContentEditor::DeleteAttachments()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/deleteattachments/).
1. Enregistrez le PDF résultant avec [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void RemoveAttachments(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->DeleteAttachments();
    editor->Save(outputFile);
}
}
```
