---
title: "Разделение PDF на отдельные страницы на C++"
linktitle: "Разделение PDF на отдельные страницы"
type: docs
weight: 30
url: /ru/cpp/split-pdf-into-single-pages/
description: "Разделить PDF на отдельные страницы на C++ с помощью фасада PdfFileEditor в Aspose.PDF."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Разделить PDF на отдельные страницы с помощью фасада PdfFileEditor"
Abstract: "Разделить PDF на отдельные страницы с использованием outputFilePattern."
---

Для выполнения этой задачи используйте [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Разделение PDF на отдельные страницы

Разделить PDF на отдельные страницы с использованием outputFilePattern.

1. Создайте [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Запишите файлы отдельных страниц с помощью [PdfFileEditor::SplitToPages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/splittopages/).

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
