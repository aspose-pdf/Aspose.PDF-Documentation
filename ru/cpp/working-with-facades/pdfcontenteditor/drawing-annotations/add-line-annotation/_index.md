---
title: "Добавление аннотации в виде линии на C++"
linktitle: "Добавление аннотации в виде линии"
type: docs
weight: 30
url: /ru/cpp/add-line-annotation/
description: "Добавление аннотации в виде линии на C++ с использованием фасада PdfContentEditor в Aspose.PDF."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Добавить аннотацию линии с использованием фасада PdfContentEditor"
Abstract: "Создать красную линейную аннотацию на странице 1 с заданными конечными точками, границей и настройками завершения линии."
---

Для выполнения этой задачи используйте [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Добавление линейной аннотации

Создать красную линейную аннотацию на странице 1 с заданными конечными точками, границей и настройками завершения линии.

1. Создайте [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Создайте линейную аннотацию с помощью [PdfContentEditor::CreateLine()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/createline/).
1. Сохраните полученный PDF с помощью [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <drawing/color.h>
#include <drawing/rectangle.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Rectangle = System::Drawing::Rectangle;
using DrawingColor = System::Drawing::Color;

void AddLineAnnotation(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->CreateLine(Rectangle(100, 100, 200, 200), u"This is line annotation", 100, 100, 200, 200, 1, 1,
                       DrawingColor::get_Red(), u"Solid", MakeArray<int32_t>({3, 2}), MakeArray<String>({u"Square"}));
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
