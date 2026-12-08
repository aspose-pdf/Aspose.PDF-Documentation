---
title: "Добавление страниц к PDF на C++"
linktitle: "Добавление страниц к PDF"
type: docs
weight: 10
url: /ru/cpp/append-pages-to-pdf/
description: "Добавление страниц к PDF на C++ с помощью фасада PdfFileEditor в Aspose.PDF."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Добавление страниц к PDF с помощью фасада PdfFileEditor"
Abstract: "Добавление страницы 1 из sampleFile в inputFile."
---

Использовать [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) для этой задачи. Пример ниже сохраняет оригинальный код C++ и шаги справочника API.

## Добавление страниц к PDF

Добавление страницы 1 из sampleFile в inputFile.

1. Создайте [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Добавьте страницы с [PdfFileEditor::Append()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/append/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AppendPagesToPdf(String inputFile, String sampleFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    pdfEditor->Append(inputFile, MakeArray<String>({sampleFile}), 1, 1, outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
