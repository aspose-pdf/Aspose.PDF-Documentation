---
title: "C++でXMLへのエクスポート"
linktitle: "XMLへのエクスポート"
type: docs
weight: 40
url: /ja/cpp/export-to-xml/
description: "Aspose.PDFのフォームファサードを用いたC++でのXMLへのエクスポート"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "フォームファサードを用いたXMLへのエクスポート"
Abstract: "結びつけられたフォームデータをXML出力ストリームへエクスポートする。"
---

このタスクには [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) を使用してください。以下の例では、元の C++ コードと API リファレンスの手順をそのまま維持しています。

## XML をエクスポート

バインドされたフォームデータを XML 出力ストリームにエクスポートします。

1. [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) を作成してください。
1. PDF の入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) にバインドします。
1. [Form::ExportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/exportxml/) を使用して XML データを書き込んでください。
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

void ExportXml(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    auto outputStream = System::IO::File::Create(outputFile);

    form->Facade::BindPdf(inputFile);
    form->ExportXml(outputStream);
}
} // namespace Facades::Examples::PDF_Form
```
