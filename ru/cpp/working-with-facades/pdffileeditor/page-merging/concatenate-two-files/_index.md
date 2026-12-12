---
title: "Объединение двух файлов PDF на C++"
linktitle: "Объединение двух файлов PDF"
type: docs
weight: 60
url: /ru/cpp/concatenate-two-files/
description: "Объединение двух файлов PDF на C++ с использованием фасада PdfFileEditor в Aspose.PDF."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Объединение двух файлов PDF с использованием фасада PdfFileEditor"
Abstract: "Объединение firstInputFile и secondInputFile в указанном порядке."
---

Для выполнения этой задачи используйте [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Объединение документов PDF

Объединение firstInputFile и secondInputFile в указанном порядке.

1. Создайте [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Объединение входных файлов с помощью [PdfFileEditor::Concatenate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/concatenate/).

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
