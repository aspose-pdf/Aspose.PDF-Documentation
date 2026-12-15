---
title: "Размещение нескольких страниц PDF на одном листе (N-Up) на C++"
linktitle: "Несколько страниц на листе (N-Up)"
type: docs
weight: 10
url: /ru/cpp/create-n-up-pdf-document/
description: "Создание N-Up PDF-документа на C++ с использованием фасада PdfFileEditor в Aspose.PDF."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Создание N-Up PDF-документа с использованием фасада PdfFileEditor"
Abstract: "Создание N-Up выходных данных с помощью макета 2×2. Создание N-Up документа в макете 2×2 и вывод сообщения об ошибке в случае, если MakeNUp возвращает false."
---

Для выполнения этой задачи используйте [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Создание N-Up PDF-документа

Создание N-Up выходных данных с помощью макета 2×2.

1. Создайте [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Создайте документ N-Up с помощью [PdfFileEditor::MakeNUp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/makenup/).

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

## Попытка создать N-Up PDF-документ

Создать N-up-документ размером 2×2 и вывести сообщение об ошибке, если метод MakeNUp возвращает false.

1. Создайте [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Создайте документ N-Up с помощью [PdfFileEditor::MakeNUp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/makenup/).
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
