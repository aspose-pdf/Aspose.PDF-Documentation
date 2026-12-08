---
title: "Изменение предпочтений просмотра PDF на C++"
linktitle: "Изменение предпочтений просмотра PDF"
type: docs
weight: 10
url: /ru/cpp/change-viewer-preferences/
description: "Изменить предпочтения просмотра PDF на C++ с помощью фасада PdfContentEditor в Aspose.PDF."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Измените PDF Предпочтения просмотра с помощью PdfContentEditor Фасада"
Abstract: "Прочитайте существующие флаги предпочтений просмотра и установите дополнительный бит, представленный 1."
---

Использовать [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) для этой задачи. Пример ниже сохраняет оригинальный код C++ и шаги справочника API.

## Изменение предпочтений просмотра

Прочитайте существующие флаги предпочтений просмотра и установите дополнительный бит, представленный 1.

1. Создайте [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Привяжите ввод PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Установите флаги просмотра с помощью [PdfContentEditor::ChangeViewerPreference()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/changeviewerpreference/).
1. Прочитайте флаги просмотра с помощью [PdfContentEditor::GetViewerPreference()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/getviewerpreference/).
1. Сохраните полученный PDF с помощью [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ChangeViewerPreferences(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->ChangeViewerPreference(editor->GetViewerPreference() | 1);
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
