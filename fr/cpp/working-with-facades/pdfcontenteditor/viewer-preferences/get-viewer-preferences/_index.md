---
title: Obtenir les préférences d’affichage PDF en C++
linktitle: Obtenir les préférences d’affichage PDF
type: docs
weight: 20
url: /fr/cpp/get-viewer-preferences/
description: Obtenir les préférences d’affichage PDF en C++ avec la facade PdfContentEditor dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Obtenir les préférences d’affichage PDF avec la facade PdfContentEditor
Abstract: Afficher les indicateurs actuels des préférences d’affichage.
---

Utiliser [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) pour cette tâche. Les exemples ci-dessous conservent le code C++ d’origine et les étapes de la référence API.

## Obtenir les préférences du visualiseur

Afficher les indicateurs actuels des préférences d’affichage.

1. Créez [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Liez l'entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Lisez les indicateurs du visualiseur avec [PdfContentEditor::GetViewerPreference()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/getviewerpreference/).
1. Affichez les résultats ou les messages de diagnostic indiqués dans l'exemple.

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
}
```
