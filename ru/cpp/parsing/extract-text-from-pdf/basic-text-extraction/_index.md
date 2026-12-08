---
title: "Основной извлечь текст на C++"
linktitle: "Основное извлечение текста"
type: docs
weight: 10
url: /ru/cpp/basic-text-extraction/
description: "Извлечь текст со всех страниц, с первой страницы или с обнаруженных абзацев с помощью Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Извлечь PDF Текст документа, страницы и абзаца на C++"
Abstract: "Изучите, как извлекать текст со всех PDF-страниц или с выбранной страницы с помощью TextAbsorber в Aspose.PDF for C++. Используйте ParagraphAbsorber для проверки обнаруженных абзацев и сбора их текста."
---

Извлечь текст со всех страниц, с первой страницы или с обнаруженных абзацев с помощью Aspose.PDF for C++.

## Извлечение текста со всех страниц

Соберите текст документа в один выходной файл.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/).
1. Передайте абсорбер методу Accept() коллекции страниц.
1. Прочитайте свойство Text абсорбера.
1. Запишите извлеченный текст в выходной файл.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ExtractTextFromAllThePages(System::String path_infile, System::String path_outfile) {


    // Open document
    auto document = MakeObject<Document>(path_infile);

    // Create TextAbsorber object to extract text
    auto textAbsorber = MakeObject<TextAbsorber>();
    // Accept the absorber for all the pages
    document->get_Pages()->Accept(textAbsorber);
    // Get the extracted text
    auto extractedText = textAbsorber->get_Text();

    System::IO::File::WriteAllText(path_outfile, extractedText);
}
```
