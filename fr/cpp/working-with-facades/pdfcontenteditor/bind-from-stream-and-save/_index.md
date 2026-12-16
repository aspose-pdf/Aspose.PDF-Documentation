---
title: Liens un flux PDF et enregistrez-le en C++
linktitle: Liens un flux PDF et enregistrez-le
type: docs
weight: 10
url: /fr/cpp/bind-from-stream-and-save/
description: Liens un flux PDF et enregistrez-le en C++ à l’aide de la façade PdfContentEditor dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Liens un flux PDF et enregistrez-le à l’aide de la façade PdfContentEditor
Abstract: Reliez l’éditeur à un flux d’entrée PDF et enregistrez-le dans outputFile.
---

Utilisez [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) pour cette tâche. Les exemples ci-dessous conservent le code C++ original et les étapes de la référence de l’API.

## Lier à partir d’un flux et enregistrer

Reliez l’éditeur à un flux d’entrée PDF et enregistrez-le dans outputFile.

1. Créez [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Liez l’entrée PDF avec [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Enregistrez le PDF résultant avec [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void BindFromStreamAndSave(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();
    auto inputStream = System::IO::File::OpenRead(inputFile);

    editor->BindPdf(inputStream);
    editor->Save(outputFile);
}
}
```
