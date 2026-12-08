---
title: "Добавление действия документа на C++"
linktitle: "Добавление действия с документом"
type: docs
weight: 20
url: /ru/cpp/add-document-action/
description: "Добавить действие документа на C++ с помощью PdfContentEditor фасада в Aspose.PDF."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Добавить действие документа с помощью PdfContentEditor фасада"
Abstract: "Назначить скрипт оповещения дополнительному действию открытия документа."
---

Использовать [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) для этой задачи. Пример ниже сохраняет оригинальный код C++ и шаги справочника API.

## Добавление действия документа

Назначить скрипт оповещения дополнительному действию открытия документа.

1. Создайте [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Привяжите ввод PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Установите действие документа с [PdfContentEditor::AddDocumentAdditionalAction()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/adddocumentadditionalaction/).
1. Сохраните полученный PDF с помощью [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddDocumentAction(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->AddDocumentAdditionalAction(PdfContentEditor::DocumentOpen,
                                        u"app.alert('Document opened with PdfContentEditor action');");
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
