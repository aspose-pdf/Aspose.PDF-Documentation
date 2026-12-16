---
title: "FDFデータをC++でインポート"
linktitle: "FDFデータをインポート"
type: docs
weight: 10
url: /ja/cpp/import-fdf-data/
description: "FDFデータをAspose.PDFのフォームフェイサードを使ってC++でインポート"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "フォームフェイサードを使ってFDFデータをインポート"
Abstract: "データファイルからFDFデータを読み取り、バインドされたフォームにインポート"
---

本タスクには [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) を使用してください。以下の例では、元の C++ コードおよび API リファレンスの手順をそのまま保持しています。

## FDF のインポート

dataFile から FDF データを読み取り、バインドされたフォームにインポートします。

1. [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) の作成してください。
1. PDF の入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) にバインドします。
1. FDF データを [Form::ImportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/importfdf/) を使用してインポートしてください。
1. 結果の PDF を [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)::`Save()` として保存してください。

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

void ImportFdf(String inputFile, String dataFile, String outputFile)
{
    auto form = MakeObject<Form>();
    auto inputStream = System::IO::File::OpenRead(dataFile);

    form->Facade::BindPdf(inputFile);
    form->ImportFdf(inputStream);
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
