---
title: "Вставка страниц в PDF на C++"
linktitle: "Вставка страниц в PDF"
type: docs
weight: 40
url: /ru/cpp/insert-pages-into-pdf/
description: "Вставьте страницы в PDF на C++ с помощью фасада PdfFileEditor в Aspose.PDF."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Вставьте страницы в PDF с помощью PdfFileEditor."
Abstract: "Вставьте страницы 1 и 2 из sampleFile после страницы 2 входного документа."
---

Использовать [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) для этой задачи. Пример ниже сохраняет оригинальный код C++ и шаги справочника API.

## Вставка страниц в PDF

Вставьте страницы 1 и 2 из sampleFile после страницы 2 входного документа.

1. Создайте [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Вставьте исходные страницы с помощью [PdfFileEditor::Insert()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/insert/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void InsertPagesIntoPdf(String inputFile, String sampleFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    pdfEditor->Insert(inputFile, 2, sampleFile, MakeArray<int32_t>({1, 2}), outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
