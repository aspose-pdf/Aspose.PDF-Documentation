---
title: C++でのラジオボタンフィールドへの入力
linktitle: ラジオボタンフィールドへの入力
type: docs
weight: 30
url: /ja/cpp/fill-radio-button-fields/
description: Aspose.PDFのフォームファサードを使用したC++でのラジオボタンフィールドへの入力
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: フォームファサードを使用したラジオボタンフィールドへの入力
Abstract: 性別フィールドのオプションインデックス0を選択する。
---

このタスクには[Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)を使用してください。以下の例では、元のC++コードおよびAPIリファレンスの手順をそのまま保持しています。

## ラジオボタンフィールドへの入力

性別フィールドのオプションインデックス0を選択する。

1. [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).の作成してください。
1. PDF 入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/). にバインドする
1. 名前付きフィールドを [Form::FillField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/fillfield/). で埋める
1. 生成された PDF を [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)::`Save()`. で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Form
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Form = Aspose::Pdf::Facades::Form;

void FillRadioButtonFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->FillField(u"gender", 0);
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
