---
title: "Перемещение штампа по индексу в C++"
linktitle: "Перемещение штампа по Индексу"
type: docs
weight: 90
url: /ru/cpp/move-stamp-by-index/
description: "Переместить штамп по индексу в C++ с помощью фасада PdfContentEditor в Aspose.PDF."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Переместить штамп по индексу с помощью фасада PdfContentEditor"
Abstract: "Переместить штамп с индексом 0 на странице 1 в позицию (200, 200)."
---

Использовать [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) для этой задачи. Пример ниже сохраняет оригинальный код C++ и шаги справочника API.

## Изменение позиции штампа

Переместить штамп с индексом 0 на странице 1 в позицию (200, 200).

1. Создайте [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Привяжите ввод PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Переместите штамп по индексу с помощью [PdfContentEditor::MoveStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/movestamp/).
1. Сохраните полученный PDF с помощью [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ChangeStampPosition(String inputFile, String outputFile)
{
    auto pdfContentEditor = MakeObject<PdfContentEditor>();

    pdfContentEditor->BindPdf(inputFile);

    int pageId = 1;
    int stampIndex = 0;
    double x = 200;
    double y = 200;

    pdfContentEditor->MoveStamp(pageId, stampIndex, x, y);

    pdfContentEditor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
