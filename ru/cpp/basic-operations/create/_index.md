---
title: "Создание PDF-документа программно"
linktitle: "Создание PDF"
type: docs
weight: 10
url: /ru/cpp/create-document/
description: "Создание PDF-документа на C++, добавление страницы и текста и сохранение с помощью Aspose.PDF."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Генерация PDF-страницы с текстом на C++"
Abstract: "Изучите, как создать документ PDF, добавить страницу и вставить TextFragment с Aspose.PDF for C++. Пример сохраняет односовершенно документ с текстом Hello World!"
---

Создавайте файлы PDF программно для отчетов, счетов и других генерируемых документов.

## Создание PDF с текстом

1. Создайте пустой [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Добавьте страницу в документ с помощью [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Создайте [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) с текстом Hello World!
1. Добавьте фрагмент текста в коллекцию [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) страницы.
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreatePDF(String path_outfile) {
    // Initialize document object
    auto document = MakeObject<Document>();
    // Add page
    auto page = document->get_Pages()->Add();

    // Add text to new page
    auto textFragment = MakeObject<TextFragment>(u"Hello World!");
    page->get_Paragraphs()->Add(textFragment);

    // Save updated PDF
    document->Save(path_outfile);
}
```
