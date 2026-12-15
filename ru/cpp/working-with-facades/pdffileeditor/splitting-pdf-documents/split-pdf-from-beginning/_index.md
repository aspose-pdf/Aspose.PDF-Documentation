---
title: "Извлечение страниц с начала PDF до указанной страницы на C++"
linktitle: "Извлечение начальных страниц"
type: docs
weight: 10
url: /ru/cpp/split-pdf-from-beginning/
description: "Разделить PDF с начала на C++ с помощью фасада PdfFileEditor в Aspose.PDF."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Разделить PDF с начала с помощью фасада PdfFileEditor"
Abstract: "Записать первые три страницы в новый PDF."
---

Для выполнения этой задачи используйте [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Разделение PDF с начала

Записать первые три страницы в новый PDF.

1. Создайте [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Запишите первый диапазон страниц с помощью [PdfFileEditor::SplitFromFirst()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/splitfromfirst/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SplitPdfFromBeginning(String inputFile, String outputFile)
{
    auto pdfFileEditor = MakeObject<PdfFileEditor>();
    pdfFileEditor->SplitFromFirst(inputFile, 3, outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
