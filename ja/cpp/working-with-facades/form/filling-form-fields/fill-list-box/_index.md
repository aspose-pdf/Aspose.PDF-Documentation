---
title: "C++ でのリストボックスの埋め込み"
linktitle: "リストボックスの埋め込み"
type: docs
weight: 40
url: /ja/cpp/fill-list-box/
description: "Aspose.PDF のフォームファサードを使用した C++ でのリストボックスの埋め込み."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "フォームファサードを使用したリストボックスの埋め込み"
Abstract: "favorite_colors を Red に設定します。"
---

タスクには [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) を使用してください。以下の例では、元の C++ コードおよび API リファレンスの手順をそのまま保持しています。

## リストボックスのフィールドの入力

favorite_colors を Red に設定する。

1. [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) を作成してください。
1. PDF の入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) にバインドする。
1. 名前付きフィールドに [Form::FillField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/fillfield/) を入力してください。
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

void FillListBoxFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->FillField(u"favorite_colors", String(u"Red"));
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
