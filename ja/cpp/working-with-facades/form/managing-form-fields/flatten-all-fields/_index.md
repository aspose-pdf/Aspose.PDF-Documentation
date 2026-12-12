---
title: "C++ ですべてのフィールドを平坦化"
linktitle: "すべてのフィールドを平坦化"
type: docs
weight: 10
url: /ja/cpp/flatten-all-fields/
description: "Aspose.PDF のフォームファサードを使用して C++ ですべてのフィールドを平坦化。"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "フォームファサードを使用してすべてのフィールドを平坦化"
Abstract: "PDF を保存する前に、すべてのフォームフィールドをページコンテンツに平坦化。"
---

本タスクには[Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)を使用してください。以下の例では、元のC++コードおよびAPIリファレンスの手順をそのまま保持しています。

## すべてのフィールドをフラット化

PDFを保存する前に、すべてのフォームフィールドをページコンテンツにフラット化します。

1. [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)を作成してください。
1. PDFの入力を[Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)にバインドします。
1. [Form::FlattenAllFields()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/flattenallfields/)を使用してフィールドをフラット化します。
1. 結果の PDF を [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)::`Save()` として保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Form
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Form = Aspose::Pdf::Facades::Form;

void FlattenAllFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->FlattenAllFields();
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
