---
title: "C++におけるフィールドの削除"
linktitle: "フィールドの削除"
type: docs
weight: 60
url: /ja/cpp/remove-field/
description: "C++におけるAspose.PDF内のFormEditorファサードを使用したフィールドの削除。"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "FormEditorファサードを使用したフィールドの削除"
Abstract: "PDFから国フィールドを削除する。"
---

[FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) をこのタスクに使用してください。以下の例では、元の C++ コードと API リファレンスの手順をそのまま保持します。

## フィールドの削除

PDF から Country フィールドを削除します。

1. [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) の作成してください。
1. PDF の入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) にバインドします。
1. [FormEditor::RemoveField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/removefield/) を使用してフィールドを削除してください。
1. 生成された PDF を [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/) として保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void RemoveField(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->RemoveField(u"Country");
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
