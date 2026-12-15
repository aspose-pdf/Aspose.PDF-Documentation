---
title: "Добавление аннотации в виде многоугольника на C++"
linktitle: "Добавление аннотации в виде многоугольника"
type: docs
weight: 40
url: /ru/cpp/add-polygon-annotation/
description: "Добавить многоугольную аннотацию на C++ с использованием фасада PdfContentEditor в Aspose.PDF."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Добавить многоугольную аннотацию с использованием фасада PdfContentEditor"
Abstract: "Создать многоугольную аннотацию 1, используя массив вершин LineInfo."
---

Для выполнения этой задачи используйте [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Добавление многоугольной аннотации

Создать многоугольную аннотацию 1, используя массив вершин LineInfo.

1. Задайте вершины многоугольника и его границы с помощью [LineInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/lineinfo/).
1. Создайте [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Создайте многоугольную аннотацию с помощью [PdfContentEditor::CreatePolygon()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/createpolygon/).
1. Сохраните полученный PDF с помощью [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/LineInfo.h>
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <drawing/rectangle.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Rectangle = System::Drawing::Rectangle;

void AddPolygonAnnotation(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    auto lineInfo = MakeObject<LineInfo>();
    lineInfo->set_BorderStyle(0);
    lineInfo->set_VerticeCoordinate(MakeArray<float>({100, 200, 150, 260, 220, 220, 200, 160}));
    editor->CreatePolygon(lineInfo, 1, Rectangle(90, 150, 150, 120), u"This is polygon annotation");
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
