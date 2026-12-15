---
title: "Добавление страницы PDF в качестве штампа на C++"
linktitle: "Штампы из страниц PDF"
type: docs
weight: 130
url: /ru/cpp/page-stamps-in-the-pdf-file/
description: "Используйте первую страницу другого PDF в качестве водяного знака на первой странице целевого PDF с помощью Aspose.PDF for C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Наложите страницу исходного PDF в качестве фона в C++"
Abstract: "Изучите, как использовать PdfPageStamp для наложения первой страницы другого PDF на первую страницу целевого документа с помощью Aspose.PDF for C++. Водяной знак использует режим фона и добавляет содержимое страницы без вставки новой страницы."
---

Используйте первую страницу другого PDF в качестве водяного знака на первой странице целевого PDF с помощью Aspose.PDF for C++.

## Наложение страницы из другого PDF

Оба PDF-документа должны содержать хотя бы одну страницу. Это наложение содержимого страницы, а не добавление новой страницы в целевой документ.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [PdfPageStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfpagestamp/) из файла pageStampFile и страницы источника номер 1.
1. Включите режим фоновой работы.
1. Вызовите [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) на целевой странице 1.
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/PdfPageStamp.h>

using namespace System;
using namespace Aspose::Pdf;

void AddPageStamp(System::String inputFile, System::String pageStampFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto pageStamp = MakeObject<PdfPageStamp>(pageStampFile, 1);
    pageStamp->set_Background(true);
    document->get_Pages()->idx_get(1)->AddStamp(pageStamp);
    document->Save(outputFile);
}
```
