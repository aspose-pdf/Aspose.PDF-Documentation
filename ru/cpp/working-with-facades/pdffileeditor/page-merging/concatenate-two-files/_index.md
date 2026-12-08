---
title: "Сцепить Два PDF Файла на C++"
linktitle: "Сцепить Два PDF Файла"
type: docs
weight: 60
url: /ru/cpp/concatenate-two-files/
description: "Сцепить Два PDF Файла на C++ с помощью PdfFileEditor фасада в Aspose.PDF."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Сцепить Два PDF Файла с помощью PdfFileEditor Фасада"
Abstract: "Сцепить firstInputFile и secondInputFile в указанном порядке."
---

Использовать [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) для этой задачи. Пример ниже сохраняет оригинальный код C++ и шаги справочника API.

## Объединение документов PDF

Сцепить firstInputFile и secondInputFile в указанном порядке.

1. Создайте [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Объедините входные файлы с [PdfFileEditor::Concatenate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/concatenate/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void MergePdfDocuments(String firstInputFile, String secondInputFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    pdfEditor->Concatenate(MakeArray<String>({firstInputFile, secondInputFile}), outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
