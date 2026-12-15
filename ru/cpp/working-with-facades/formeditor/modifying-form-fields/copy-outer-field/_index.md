---
title: "Копирование внешнего поля на C++"
linktitle: "Копирование внешнего поля"
type: docs
weight: 30
url: /ru/cpp/copy-outer-field/
description: "Скопируйте внешнее поле в C++ с использованием фасада FormEditor в Aspose.PDF."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Скопируйте внешнее поле с использованием фасада FormEditor"
Abstract: "Создайте новое одностраничное назначение PDF и скопируйте имя (First Name) из источника PDF на него."
---

Для выполнения этой задачи используйте [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Копирование внешнего поля

Создайте новое одностраничное назначение PDF и скопируйте имя (First Name) из источника PDF на него.

1. Создайте [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. Создайте или откройте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и подготовьте его страницы, как показано на рисунке.
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Скопируйте поле из другого PDF с помощью [FormEditor::CopyOuterField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/copyouterfield/).
1. Сохраните полученный PDF с помощью [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CopyOuterField(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();

    document->get_Pages()->Add();
    document->Save(outputFile);

    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(outputFile);
    editor->CopyOuterField(inputFile, u"First Name", 1, 200, 600);
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
