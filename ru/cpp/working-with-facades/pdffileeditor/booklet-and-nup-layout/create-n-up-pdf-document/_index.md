---
title: "Создание на C++ PDF-документа с несколькими страницами на листе"
linktitle: "Создание PDF-документа с размещением нескольких страниц на листе"
type: docs
weight: 10
url: /ru/cpp/create-n-up-pdf-document/
description: "Создать N-Up PDF Документ на C++ с помощью фасада PdfFileEditor в Aspose.PDF."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Создать N-Up PDF-документ с помощью PdfFileEditor фасада"
Abstract: "Создать N-up вывод с использованием размещения 2 на 2. Создать документ N-up 2 на 2 и вывести сообщение об ошибке, если MakeNUp возвращает false."
---

Использовать [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) для этой задачи. Пример ниже сохраняет оригинальный код C++ и шаги справочника API.

## Создание PDF-документа с размещением нескольких страниц на листе

Создать N-up вывод с использованием размещения 2 на 2.

1. Создайте [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Создайте N-up вывод с помощью [PdfFileEditor::MakeNUp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/makenup/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CreateNupPdfDocument(String inputFile, String outputFile)
{
    auto nupMaker = MakeObject<PdfFileEditor>();
    nupMaker->MakeNUp(inputFile, outputFile, 2, 2);
}
} // namespace  Facades::Examples::PDF_FileEditor
```

## Попробовать создать N-up PDF-документ

Создать документ N-up 2 на 2 и вывести сообщение об ошибке, если MakeNUp возвращает false.

1. Создайте [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Создайте N-up вывод с помощью [PdfFileEditor::MakeNUp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/makenup/).
1. Выведите результаты или диагностические сообщения, показанные в примере.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <iostream>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void TryCreateNupPdfDocument(String inputFile, String outputFile)
{
    auto nupMaker = MakeObject<PdfFileEditor>();
    if (!nupMaker->MakeNUp(inputFile, outputFile, 2, 2))
    {
        std::cout << "Failed to create N-Up PDF document." << std::endl;
    }
}
} // namespace  Facades::Examples::PDF_FileEditor
```
