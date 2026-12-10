---
title: "Вывести список штампов на C++"
linktitle: "Список штампов"
type: docs
weight: 70
url: /ru/cpp/list-stamps/
description: "Вывести список штампов на C++ с помощью фасада PdfContentEditor в Aspose.PDF."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Вывести список штампов с помощью фасада PdfContentEditor"
Abstract: "Вывести количество штампов, возвращённых для страницы 1."
---

Для выполнения этой задачи используйте [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Вывести список штампов

Вывести количество штампов, возвращённых для страницы 1.

1. Создайте [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Считать информацию штампа со страницы с использованием [PdfContentEditor::GetStamps()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/getstamps/).
1. Выведите результаты или диагностические сообщения, показанные в примере.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <Aspose.PDF.Cpp/Facades/StampInfo.h>
#include <drawing/image.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ListStamps(String inputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    auto stamps = editor->GetStamps(1);
    std::cout << "Stamps on page 1: " << stamps->get_Length() << std::endl;
}
} // namespace Facades::Examples::PDF_ContentEditor
```
