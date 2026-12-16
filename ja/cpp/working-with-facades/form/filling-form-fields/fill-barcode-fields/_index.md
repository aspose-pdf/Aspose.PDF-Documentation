---
title: C++でのバーコードフィールドの入力
linktitle: バーコードフィールドの入力
type: docs
weight: 50
url: /ja/cpp/fill-barcode-fields/
description: Aspose.PDFにおけるフォームファサードを使用したC++でのバーコードフィールドの入力
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: フォームファサードを使用したバーコードフィールドの入力
Abstract: product_barcodeを123456789012に設定します。
---

このタスクには[Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)を使用します。以下の例では、元のC++コードおよびAPIリファレンスの手順をそのまま保持しています。

## バーコードフィールドの入力

product_barcodeを123456789012に設定します。

1. [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).の作成してください。
1. PDF 入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/). にバインドする
1. バーコードフィールドの値を [Form::FillBarcodeField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/fillbarcodefield/). で設定してください。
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

void FillBarcodeFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->FillBarcodeField(u"product_barcode", u"123456789012");
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
