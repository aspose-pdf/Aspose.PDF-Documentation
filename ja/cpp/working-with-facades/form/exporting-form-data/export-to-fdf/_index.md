---
title: "C++でFDFへのエクスポート"
linktitle: "FDFへのエクスポート"
type: docs
weight: 10
url: /ja/cpp/export-to-fdf/
description: "Aspose.PDFのフォームファサードを用いたC++でのFDFへのエクスポート"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "フォームファサードを用いたFDFへのエクスポート"
Abstract: "バインドされたフォームデータを FDF 出力ストリームにエクスポートします。"
---

このタスクには [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) を使用してください。以下の例では、元の C++ コードおよび API リファレンスの手順をそのまま保持しています。

## FDF をエクスポート

バインドされたフォームデータを FDF 出力ストリームにエクスポートします。

1. [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)を作成してください。
1. PDFの入力を[Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)にバインドします。
1. [Form::ExportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/exportfdf/) を使用して FDF データを書き込んでください。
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

void ExportFdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    auto outputStream = System::IO::File::Create(outputFile);

    form->Facade::BindPdf(inputFile);
    form->ExportFdf(outputStream);
}
} // namespace Facades::Examples::PDF_Form
```
