---
title: C++でのテキストフィールドの入力
linktitle: テキストフィールドの入力
type: docs
weight: 10
url: /ja/cpp/fill-text-fields/
description: Aspose.PDFにおけるC++のフォームフェイサッド（Form facade）でテキストフィールドを入力する
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: フォームフェイサッド（Form facade）でテキストフィールドを入力する
Abstract: 氏名、住所、メールアドレスをサンプルの連絡先情報で入力する
---

このタスクには[Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)を使用します。以下の例では、元のC++コードおよびAPIリファレンスの手順をそのまま保持しています。

## テキストフィールドの入力

氏名、住所、メールアドレスをサンプルの連絡先情報で入力する

1. [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).を作成してください。
1. PDF 入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/). にバインドする
1. 名前付きフィールドを [Form::FillField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/fillfield/). で埋める
1. 結果の PDF を [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)::`Save()`. で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Form
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Form = Aspose::Pdf::Facades::Form;

void FillTextFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->FillField(u"name", String(u"John Doe"));
    form->FillField(u"address", String(u"123 Main St, Anytown, USA"));
    form->FillField(u"email", String(u"john.doe@example.com"));
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
