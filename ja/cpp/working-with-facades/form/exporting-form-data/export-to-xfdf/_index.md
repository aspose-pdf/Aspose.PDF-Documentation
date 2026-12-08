---
title: XFDF へ C++ でエクスポート
linktitle: XFDF へエクスポート
type: docs
weight: 20
url: /ja/cpp/export-to-xfdf/
description: Aspose.PDF の Form ファサードを使用して、XFDF へ C++ でエクスポート
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: XFDF を Form ファサードでエクスポート
Abstract: バインドされたフォームデータを XFDF 出力ストリームへエクスポート
---

このタスクには [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) を使用します。以下の例では、元の C++ コードおよび API リファレンスの手順をそのまま保持しています。

## XFDF をエクスポート

バインドされたフォームデータを XFDF 出力ストリームへエクスポート

1. [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/). の作成してください。
1. PDF の入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/). にバインド
1. XFDF データを [Form::ExportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/exportxfdf/). で書き込んでください。
1. 出力ストリームをエクスポートされたデータファイルとして使用してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Form
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Form = Aspose::Pdf::Facades::Form;

void ExportXfdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    auto outputStream = System::IO::File::Create(outputFile);

    form->Facade::BindPdf(inputFile);
    form->ExportXfdf(outputStream);
}
} // namespace Facades::Examples::PDF_Form
```
