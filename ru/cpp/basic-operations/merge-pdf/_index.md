---
title: "Объединение PDF-файлов на C++"
linktitle: "Объединение PDF-файлов"
type: docs
weight: 50
url: /ru/cpp/merge-pdf/
description: "Объедините два PDF-файла в один документ на C++, добавляя страницы с помощью Aspose.PDF."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Объедините два PDF-документа, добавляя страницы на C++"
Abstract: "Изучите, как объединить два PDF-файла с помощью Aspose.PDF for C++. Откройте оба документа, добавьте страницы второго документа к первому и сохраните объединенный PDF."
---

Объедините связанные PDF-файлы в один документ, добавляя их коллекции страниц.

## Объединение двух PDF-документов

1. Откройте оба входных файла как объекты [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Добавьте страницы второго документа к первому с помощью [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Сохраните результат с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;


void MergeDocuments(String inputDir, String outputFile) {
	auto inputFile1 = System::IO::Path::Combine(inputDir, u"sample1.pdf");
	auto inputFile2 = System::IO::Path::Combine(inputDir, u"sample2.pdf");
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    document1->get_Pages()->Add(document2->get_Pages());
    document1->Save(outputFile);
}
```
