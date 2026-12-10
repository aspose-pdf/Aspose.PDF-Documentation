---
title: "Создание PDF брошюру на C++"
linktitle: "Создание PDF брошюру"
type: docs
weight: 20
url: /ru/cpp/create-pdf-booklet/
description: "Создать PDF брошюру на C++ с использованием фасада PdfFileEditor в Aspose.PDF."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Создать PDF брошюру с использованием фасада PdfFileEditor"
Abstract: "Создать вывод брошюры с использованием метода MakeBookplet по умолчанию. Создать брошюру и вывести сообщение об ошибке, если метод MakeBooklet возвращает false."
---

Для выполнения этой задачи используйте [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Создание PDF брошюру

Создать выходные данные буклета с использованием перегрузки MakeBookplet по умолчанию.

1. Создайте [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Сгенерируйте выходные данные буклета с помощью [PdfFileEditor::MakeBooklet()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/makebooklet/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CreatePdfBooklet(String inputFile, String outputFile)
{
    auto bookletMaker = MakeObject<PdfFileEditor>();
    bookletMaker->MakeBooklet(inputFile, outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```

## Попытаться создать буклет PDF

Создать буклет и вывести сообщение об ошибке, если метод MakeBooklet вернёт значение false.

1. Создайте [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Сгенерируйте выходные данные буклета с помощью [PdfFileEditor::MakeBooklet()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/makebooklet/).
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

void TryCreatePdfBooklet(String inputFile, String outputFile)
{
    auto bookletMaker = MakeObject<PdfFileEditor>();
    if (!bookletMaker->MakeBooklet(inputFile, outputFile))
    {
        std::cout << "Failed to create booklet." << std::endl;
    }
}
} // namespace  Facades::Examples::PDF_FileEditor
```
