---
title: "C++でのリスト項目の削除"
linktitle: "リスト項目の削除"
type: docs
weight: 40
url: /ja/cpp/del-list-item/
description: "Aspose.PDF内のFormEditorファサードを使用したC++でのリスト項目の削除。"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "FormEditorファサードを使用したリスト項目の削除"
Abstract: "国選択フィールドからUKを削除します。"
---

このタスクには [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) を使用します。以下の例では、元の C++ コードおよび API リファレンスの手順をそのまま保持します。

## リスト項目の削除

国の選択フィールドから UK を削除します。

1. [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) の作成してください。
1. PDF の入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) にバインドします。
1. [FormEditor::DelListItem()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/dellistitem/) を使用して選択された選択肢を削除してください。
1. 結果の PDF を [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void DeleteListItem(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->DelListItem(u"Country", u"UK");
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
