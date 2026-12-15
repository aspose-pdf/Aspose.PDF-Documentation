---
title: "Извлечение страниц с указанной страницы до конца PDF на C++"
linktitle: "Извлечение последних страниц"
type: docs
weight: 40
url: /ru/cpp/split-pdf-to-end/
description: "Разделить PDF с начала и до конца в C++ с использованием фасада PdfFileEditor в Aspose.PDF."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Разделить PDF с начала и до конца с использованием фасада PdfFileEditor"
Abstract: "Записать страницы со страницы 2 до конца в новый PDF."
---

Для выполнения этой задачи используйте [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Разделение PDF с начала и до конца

Записать страницы со страницы 2 до конца в новый PDF.

1. Создайте [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Запишите диапазон конечных страниц с помощью [PdfFileEditor::SplitToEnd()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/splittoend/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SplitPdfToEnd(String inputFile, String outputFile)
{
    auto pdfFileEditor = MakeObject<PdfFileEditor>();
    pdfFileEditor->SplitToEnd(inputFile, 2, outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
