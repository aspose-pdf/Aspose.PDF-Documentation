---
title: "Разделение PDF-файлов на C++"
linktitle: "Разделение PDF-файлов"
type: docs
weight: 60
url: /ru/cpp/split-pdf/
description: "Разбить PDF на отдельные односторонние файлы на C++ с помощью Aspose.PDF."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Экспортировать каждую PDF-страницу в отдельный файл на C++"
Abstract: "Изучите, как разделить PDF на отдельные одностраничные документы с помощью Aspose.PDF for C++. Копируйте каждую исходную страницу в новый документ и сохраните его с уникальным именем файла, сообщая об ошибках страницы, пока продолжаете обработку."
---

Экспортируйте каждую страницу PDF в отдельный файл для проверки или дальнейшей обработки.

## Разделение PDF на одностраничные файлы

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Проходите по [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/), начиная с индекса 1.
1. Создайте пустой [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) для каждой страницы.
1. Копируйте исходную страницу в новый документ с помощью [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Сохраните каждый документ с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) под уникальным именем, например page_1.pdf.
1. Сообщайте об ошибках обработки страниц и продолжайте работу с оставшимися страницами.

```cpp
#include <system/io/path.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocument(String inputFile, String outputDir) {
    auto document = MakeObject<Document>(inputFile);
    try {
        
        for (int pageCount = 1; pageCount <= document->get_Pages()->get_Count(); pageCount++) {
            auto newDocument = MakeObject<Document>();
            try {
                auto page = document->get_Pages()->idx_get(pageCount);
                newDocument->get_Pages()->CopyPage(page);
                auto outputFile = System::IO::Path::Combine(outputDir, System::String::Format(u"page_{0}.pdf", pageCount));
                newDocument->Save(outputFile);
            }
            catch (std::exception& e) {
                std::cerr << e.what();
            }            
        }
    }
    catch (std::exception& e) {
        std::cerr << e.what();
    }
}
```
