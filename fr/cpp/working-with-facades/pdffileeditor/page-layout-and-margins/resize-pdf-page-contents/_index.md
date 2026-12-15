---
title: Redimensionner le contenu des pages PDF en C++
linktitle: Redimensionner le contenu des pages PDF
type: docs
weight: 30
url: /fr/cpp/resize-pdf-page-contents/
description: Redimensionner le contenu des pages PDF en C++ à l’aide de la facade PdfFileEditor dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Redimensionner le contenu des pages PDF à l’aide de la facade PdfFileEditor
Abstract: Redimensionner le contenu des pages 1 et 3 à l’aide des dimensions 400 et 750. Déclencher une erreur si ResizeContents renvoie false. Redimensionner le contenu des pages 1 et 2 à l’aide de marges basées sur des pourcentages de 10 % de chaque côté.
---

Utiliser [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) pour cette tâche. Les exemples ci-dessous conservent le code C++ original ainsi que les étapes de la documentation de référence de l’API.

## Redimensionner le contenu des pages du PDF

Redimensionner le contenu des pages 1 et 3 en utilisant les dimensions 400 et 750. Lancer une erreur si la fonction ResizeContents renvoie false.

1. Créez [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Redimensionner le contenu des pages avec [PdfFileEditor::ResizeContents()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/resizecontents/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <stdexcept>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ResizePdfPageContents(String inputFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    if (!pdfEditor->ResizeContents(inputFile, outputFile, MakeArray<int32_t>({1, 3}), 400, 750))
    {
        throw std::runtime_error("Failed to resize PDF page contents.");
    }
}
}
```

## Redimensionner le contenu en utilisant des marges exprimées en pourcentage

Redimensionner le contenu des pages 1 et 2 en utilisant des marges exprimées en pourcentage de 10 % de chaque côté.

1. Créez [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Redimensionner le contenu de la page avec [PdfFileEditor::ResizeContents()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/resizecontents/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ResizePdfPageContents2(String inputFile, String outputFile)
{
    auto fileEditor = MakeObject<PdfFileEditor>();

    auto parameters = MakeObject<PdfFileEditor::ContentsResizeParameters>(

        PdfFileEditor::ContentsResizeValue::Percents(10),

        nullptr,

        PdfFileEditor::ContentsResizeValue::Percents(10),

        PdfFileEditor::ContentsResizeValue::Percents(10),

        nullptr,

        PdfFileEditor::ContentsResizeValue::Percents(10));

    fileEditor->ResizeContents(inputFile, outputFile, MakeArray<int32_t>({1, 2}), parameters);
}
}
```
