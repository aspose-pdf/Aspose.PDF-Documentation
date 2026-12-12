---
title: Supprimer toutes les images à partir de PDF en C++
linktitle: Supprimer toutes les images à partir de PDF
type: docs
weight: 10
url: /fr/cpp/delete-all-images/
description: Supprimer toutes les images à partir de PDF en C++ à l’aide de la facade PdfContentEditor dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Supprimer toutes les images à partir de PDF à l’aide de la facade PdfContentEditor
Abstract: Appelez DeleteImage() sans arguments pour supprimer les images du PDF lié.
---

Utilisez [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) pour cette tâche. Les exemples ci-dessous conservent le code C++ et les étapes de référence d’API originaux.

## Supprimer les images

Appelez DeleteImage() sans arguments pour supprimer les images du PDF lié.

1. Créez [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Supprimez les images avec [PdfContentEditor::DeleteImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/deleteimage/).
1. Enregistrez le PDF résultant avec [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void DeleteImages(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->DeleteImage();
    editor->Save(outputFile);
}
}
```
