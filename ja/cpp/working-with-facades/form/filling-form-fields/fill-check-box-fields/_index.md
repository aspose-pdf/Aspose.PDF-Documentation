---
title: C++でチェックボックスフィールドを入力する
linktitle: チェックボックスフィールドを入力する
type: docs
weight: 20
url: /ja/cpp/fill-check-box-fields/
description: Aspose.PDFのフォームファサードを使用してC++でチェックボックスフィールドを入力する
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: フォームファサードを使用してチェックボックスフィールドを入力する
Abstract: subscribe_newsletterおよびaccept_termsをエクスポート値の「Yes」に設定します。
---

このタスクには[Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)を使用します。以下の例では、元のC++コードおよびAPIリファレンスの手順をそのまま保持しています。

## チェックボックスフィールドの入力

subscribe_newsletterおよびaccept_termsをエクスポート値の「Yes」に設定します。

1. [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).を作成してください。
1. PDF の入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/). にバインドする
1. 名前付きフィールドを [Form::FillField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/fillfield/). で埋める
1. PDF を [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)::`Save()`. で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Form
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Form = Aspose::Pdf::Facades::Form;

void FillCheckBoxFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->FillField(u"subscribe_newsletter", String(u"Yes"));
    form->FillField(u"accept_terms", String(u"Yes"));
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
