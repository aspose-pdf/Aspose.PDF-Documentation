---
title: "Добавление текстовых аннотаций на C++"
linktitle: "Добавление текстовых аннотаций"
type: docs
weight: 50
url: /ru/cpp/add-text-annotation/
description: "Добавление текстовых аннотаций на C++ с помощью фасада PdfContentEditor в Aspose.PDF."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Добавление текстовых аннотаций с помощью фасада PdfContentEditor"
Abstract: "Создание открытой текстовой аннотации с названием «Текстовая аннотация» на странице 1."
---

Для выполнения этой задачи используйте [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Добавление текстовой аннотации

Создание открытой текстовой аннотации с названием «Текстовая аннотация» на странице 1.

1. Создайте [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Создание текстовой аннотации с помощью [PdfContentEditor::CreateText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/createtext/).
1. Сохраните полученный PDF с помощью [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <drawing/rectangle.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Rectangle = System::Drawing::Rectangle;

void AddTextAnnotation(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->CreateText(Rectangle(100, 400, 50, 50), u"Text Annotation", u"This is a text annotation", true, u"Insert",
                       1);
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
