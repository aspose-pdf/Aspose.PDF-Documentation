---
title: C++でフィールドスクリプトを設定する
linktitle: フィールドスクリプトを設定する
type: docs
weight: 30
url: /ja/cpp/set-field-script/
description: C++で、Aspose.PDF の FormEditor ファサードを使用してフィールドスクリプトを設定する。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: FormEditor ファサードを使用してフィールドスクリプトを設定する
Abstract: Script_Demo_Button にアラートスクリプトを追加し、その後2番目のアラートスクリプトに置き換える。
---

このタスクには [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) を使用してください。以下の例は元の C++ コードと API リファレンスの手順を保持しています。

## フィールドスクリプトの設定

Script_Demo_Button にアラートスクリプトを追加し、その後2番目のアラートスクリプトに置き換える。

1. [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/). の作成してください。
1. PDF 入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/). にバインド
1. [FormEditor::AddFieldScript()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/addfieldscript/). を使用してフィールドスクリプトを追加してください。
1. [FormEditor::SetFieldScript()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/setfieldscript/). を使用してフィールドスクリプトを置換してください。
1. [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/). を使用して生成された PDF を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SetFieldScript(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->AddFieldScript(u"Script_Demo_Button", u"app.alert('Script 1 has been executed');");
    editor->SetFieldScript(u"Script_Demo_Button", u"app.alert('Script 2 has been executed');");
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
