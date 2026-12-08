---
title: "Создание PDF-документа программно"
linktitle: "Создание PDF"
type: docs
weight: 10
url: /ru/cpp/create-document/
description: "Создать PDF-документ на C++, добавить страницу и текст, и сохранить его с помощью Aspose.PDF."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Создать PDF-страницу с текстом на C++"
Abstract: "Изучить, как создать PDF-документ, добавить страницу и вставить TextFragment с Aspose.PDF for C++. Пример сохраняет однотабличный документ, содержащий текст Hello World!"
---

Создавать PDF-файлы программно для отчетов, счетов и других генерируемых документов.

## Создание PDF с текстом

1. Создайте пустой [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Добавьте страницу в документ с [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Создайте [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/), содержащий привет мир!
1. Добавьте фрагмент текста в коллекцию [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) страницы.
1. Сохраните результат с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
