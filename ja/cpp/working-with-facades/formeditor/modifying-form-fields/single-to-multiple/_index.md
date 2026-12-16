---
title: "C++における単一行フィールドから複数行フィールドへの変更"
linktitle: "単一行フィールドから複数行フィールドへの変更"
type: docs
weight: 80
url: /ja/cpp/single-to-multiple/
description: "Aspose.PDF内のFormEditorファサードを使用したC++における単一行フィールドから複数行フィールドへの変更。"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "FormEditorファサードを使用した単一行フィールドから複数行フィールドへの変更"
Abstract: "市区町村を単一行フィールドから複数行フィールドに変換する。"
---

本タスクには [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) を使用してください。以下の例では、元の C++ コードおよび API リファレンスの手順をそのまま保持しています。

## 単一行から複数行へ

市名フィールドを単一行フィールドから複数行フィールドに変換します。

1. [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) を作成してください。
1. PDF の入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) にバインドします。
1. [FormEditor::Single2Multiple()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/single2multiple/) で複数行入力を有効にします。
1. 結果の PDF を [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SingleToMultiple(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->Single2Multiple(u"City");
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
