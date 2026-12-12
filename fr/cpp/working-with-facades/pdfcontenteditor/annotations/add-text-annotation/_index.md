---
title: Ajouter des annotations de texte en C++
linktitle: Ajouter des annotations de texte
type: docs
weight: 50
url: /fr/cpp/add-text-annotation/
description: Ajouter des annotations de texte en C++ avec la façade PdfContentEditor dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ajouter des annotations de texte avec la façade PdfContentEditor
Abstract: Créer une annotation de texte ouverte intitulée « Text Annotation » sur la page 1.
---

Utilisez [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) pour cette tâche. Les exemples ci-dessous conservent le code C++ et les étapes de la référence API originaux.

## Ajouter une annotation textuelle

Créer une annotation de texte ouverte intitulée « Text Annotation » sur la page 1.

1. Créez [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Liez l'entrée PDF avec [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Créez l'annotation textuelle avec [PdfContentEditor::CreateText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/createtext/).
1. Enregistrez le PDF résultant avec [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <drawing/rectangle.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Rectangle = System::Drawing::Rectangle;

void AddTextAnnotation(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->CreateText(Rectangle(100, 400, 50, 50), u"Text Annotation", u"This is a text annotation", true, u"Insert",
                       1);
    editor->Save(outputFile);
}
}
```
