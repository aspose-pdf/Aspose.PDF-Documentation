---
title: XFDF データを C++ にインポートする
linktitle: XFDF データをインポートする
type: docs
weight: 20
url: /ja/cpp/import-xfdf-data/
description: Aspose.PDF の Form ファサードを使用して XFDF データを C++ にインポートする。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Form ファサードを使用して XFDF データをインポートする
Abstract: dataFile から XFDF データを読み取り、バインドされたフォームにインポートする。
---

このタスクには [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) を使用してください。以下の例では、元の C++ コードおよび API リファレンス手順をそのまま保持しています。

## XFDF のインポート

dataFile から XFDF データを読み取り、バインドされたフォームにインポートする。

1. [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/). を作成してください。
1. PDF 入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/). にバインド
1. XFDF データを [Form::ImportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/importxfdf/). でインポートしてください。
1. PDF を [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)::`Save()`. で保存してください。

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

void ImportXfdf(String inputFile, String dataFile, String outputFile)
{
    auto form = MakeObject<Form>();
    auto inputStream = System::IO::File::OpenRead(dataFile);

    form->Facade::BindPdf(inputFile);
    form->ImportXfdf(inputStream);
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
