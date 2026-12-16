---
title: C++でのフォームフィールドの名前変更
linktitle: フォームフィールドの名前変更
type: docs
weight: 30
url: /ja/cpp/rename-form-fields/
description: Aspose.PDFにおけるC++でのフォームフィールドの名前変更（Formファサードを使用）
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Formファサードを使用したフォームフィールドの名前変更
Abstract: First Name および Last Name を NewFirstName および NewLastName に変更します。
---

このタスクには [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) を使用します。以下の例では、元のC++コードおよびAPIリファレンスの手順を保持しています。

## フォームフィールドの名前変更

First Name および Last Name を NewFirstName および NewLastName に変更します。

1. [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/). を作成してください。
1. PDF 入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/). でバインドする
1. [Form::RenameField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/renamefield/). でフィールド名を変更する
1. PDF の結果を [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)::`Save()`. で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Form
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Form = Aspose::Pdf::Facades::Form;

void RenameFormFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->RenameField(u"First Name", u"NewFirstName");
    form->RenameField(u"Last Name", u"NewLastName");
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
