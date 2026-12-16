---
title: C++でのフィールド名の変更
linktitle: フィールド名の変更
type: docs
weight: 70
url: /ja/cpp/rename-field/
description: Aspose.PDFのFormEditorファサードを使用してC++でフィールド名を変更する。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: FormEditorファサードを使用してフィールド名を変更する。
Abstract: 「City」を「Town」に変更する。
---

このタスクには[FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)を使用します。以下の例では、元のC++コードおよびAPIリファレンスの手順をそのまま保持しています。

## フィールド名の変更

「City」を「Town」に変更する。

1. [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).の作成してください。
1. PDF 入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/). にバインドする
1. フィールド名を [FormEditor::RenameField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/renamefield/). に変更する
1. 結果の PDF を [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void RenameField(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->RenameField(u"City", u"Town");
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
