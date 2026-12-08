---
title: "Разделение PDF на отдельные страницы на C++"
linktitle: "Разделение PDF на отдельные страницы"
type: docs
weight: 30
url: /ru/cpp/split-pdf-into-single-pages/
description: "Разделить PDF на отдельные страницы в C++ с помощью PdfFileEditor фасада в Aspose.PDF."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Разделить PDF на отдельные страницы с помощью PdfFileEditor фасада"
Abstract: "Разделить PDF на отдельные страницы с помощью outputFilePattern."
---

Использовать [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) для этой задачи. Пример ниже сохраняет оригинальный код C++ и шаги справочника API.

## Разделение PDF на отдельные страницы

Разделить PDF на отдельные страницы с помощью outputFilePattern.

1. Создайте [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Запишите отдельные файлы страниц с помощью [PdfFileEditor::SplitToPages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/splittopages/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SplitPdfIntoSinglePages(String inputFile, String outputFilePattern)
{
    auto pdfFileEditor = MakeObject<PdfFileEditor>();
    pdfFileEditor->SplitToPages(inputFile, outputFilePattern);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
