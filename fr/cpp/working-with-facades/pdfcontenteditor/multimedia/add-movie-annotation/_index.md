---
title: Ajouter une annotation vidéo en C++
linktitle: Ajouter une annotation vidéo
type: docs
weight: 10
url: /fr/cpp/add-movie-annotation/
description: Ajouter une annotation vidéo en C++ à l’aide de la facade PdfContentEditor dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ajouter une annotation vidéo avec la facade PdfContentEditor
Abstract: Créer une annotation vidéo sur la page 1 à l’aide du fichier vidéo et du rectangle d’affichage fourni.
---

Utiliser [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) pour cette tâche. Les exemples ci-dessous conservent le code C++ et les étapes de référence de l’API d’origine.

## Ajouter une annotation vidéo

Créer une annotation vidéo sur la page 1 à l’aide du fichier vidéo et du rectangle d’affichage fourni.

1. Créez [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Créez l’annotation vidéo avec [PdfContentEditor::CreateMovie()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/createmovie/).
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

void AddMovieAnnotation(String inputFile, String movieFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->CreateMovie(Rectangle(80, 500, 220, 120), movieFile, 1);
    editor->Save(outputFile);
}
}
```
