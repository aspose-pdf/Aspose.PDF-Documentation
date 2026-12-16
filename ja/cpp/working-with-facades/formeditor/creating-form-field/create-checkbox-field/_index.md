---
title: C++でチェックボックスフィールドを作成する
linktitle: チェックボックスフィールドを作成する
type: docs
weight: 10
url: /ja/cpp/create-checkbox-field/
description: Aspose.PDF における FormEditor ファサードを使用して C++ でチェックボックスフィールドを作成する。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: FormEditor ファサードを使用してチェックボックスフィールドを作成する
Abstract: ページ1にチェックボックス1を、その名前、キャプション、および矩形とともに追加する。
---

このタスクには [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) を使用してください。以下の例では、元のC++コードおよびAPIリファレンスの手順をそのまま保持しています。

## チェックボックスフィールドの作成

ページ1にチェックボックス1を、その名前、キャプション、および矩形とともに追加する。

1. [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/). を作成してください。
1. PDF 入力フィールドを [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/). にバインドする
1. [FormEditor::AddField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/addfield/). を使用してフィールドを作成してください。
1. [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/). を使用して結果の PDF を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/FieldType.h>
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CreateCheckBoxField(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->AddField(FieldType::CheckBox, u"checkbox1", u"Check Box 1", 1, 240, 498, 256, 514);
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
