---
title: C++でのフィールド値の取得
linktitle: フィールド値の取得
type: docs
weight: 50
url: /ja/cpp/get-field-values/
description: Aspose.PDF内のフォームファサードを使用したC++でのフィールド値の取得。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: フォームファサードを使用したフィールド値の取得
Abstract: フィールド名を列挙し、各フィールドの現在の値を表示します。
---

このタスクには[Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)を使用します。以下の例では、元のC++コードおよびAPIリファレンスの手順をそのまま保持しています。

## フォームフィールドの検証

フィールド名を列挙し、各フィールドの現在の値を表示します。

1. [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).の作成してください。
1. PDF 入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/). でバインドする
1. [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/). を通じてフィールド名を読み取ってください。
1. [Form::GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/getfield/). で各フィールドの値を読み取ってください。
1. 例に示されている結果または診断メッセージを出力してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_Form
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Form = Aspose::Pdf::Facades::Form;

void InspectFormFields(String inputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);

    for (auto fieldName : form->get_FieldNames())
    {
        std::cout << fieldName << " = " << form->GetField(fieldName) << std::endl;
    }
}
} // namespace Facades::Examples::PDF_Form
```
