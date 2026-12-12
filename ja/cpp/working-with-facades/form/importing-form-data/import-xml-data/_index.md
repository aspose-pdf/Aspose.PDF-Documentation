---
title: "C++でXMLデータをインポートする"
linktitle: "XMLデータをインポートする"
type: docs
weight: 40
url: /ja/cpp/import-xml-data/
description: "C++でXMLデータをインポートする（Aspose.PDFのフォームファサードを使用）"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "フォームファサードを使用してXMLデータをインポートする"
Abstract: "データファイルからXMLデータを読み取り、バインドされたフォームにインポートする"
---

このタスクには [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) を使用してください。以下の例では、元の C++ コードおよび API リファレンスの手順をそのまま保持します。

## XML のインポート

dataFile から XML データを読み取り、バインドされたフォームにインポートする。

1. [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) を作成してください。
1. PDF の入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) にバインドする。
1. [Form::ImportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/importxml/) を使用して XML データをインポートしてください。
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

void ImportXml(String inputFile, String dataFile, String outputFile)
{
    auto form = MakeObject<Form>();
    auto inputStream = System::IO::File::OpenRead(dataFile);

    form->Facade::BindPdf(inputFile);
    form->ImportXml(inputStream);
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
