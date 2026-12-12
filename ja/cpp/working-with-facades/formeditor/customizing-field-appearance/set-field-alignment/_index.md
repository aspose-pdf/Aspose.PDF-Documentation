---
title: "C++でのフィールドの配置設定"
linktitle: "フィールドの配置設定"
type: docs
weight: 30
url: /ja/cpp/set-field-alignment/
description: "Aspose.PDF内のFormEditorファサードを使用したC++でのフィールドの配置設定。"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "FormEditorファサードを使用したフィールドの配置設定"
Abstract: "「名前」のテキストを中央揃えにする。"
---

このタスクには[FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)を使用します。以下の例では、元のC++コードとAPIリファレンスの手順をそのまま保持しています。

## フィールドの配置の設定

「名」のテキストを中央揃えにする。

1. [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)を作成してください。
1. PDFの入力を[Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)にバインドする。
1. [FormEditor::SetFieldAlignment()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/setfieldalignment/)を使用してフィールドの配置を設定してください。
1. 結果の PDF を [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <Aspose.PDF.Cpp/Facades/FormFieldFacade.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SetFieldAlignment(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->SetFieldAlignment(u"First Name", FormFieldFacade::AlignCenter);
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
