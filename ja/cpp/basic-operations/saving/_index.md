---
title: プログラムから PDF ドキュメントを保存する
linktitle: PDF を保存する
type: docs
weight: 30
url: /ja/cpp/save-pdf-document/
description: C++ で PDF ドキュメントをファイルまたはストリームに保存し、Aspose.PDF を使用してドキュメントを PDF/A-3u に変換します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: PDF をファイルまたはストリームに保存し、C++ で PDF/A に変換する
Abstract: Aspose.PDF for C++ を使用して、PDF ドキュメントの変更をファイルまたはストリームに保存する方法を学びます。別の例では、ドキュメントを PDF/A-3u に変換して保存します。
---

[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を使用して、PDF への変更を永続化します。

## PDF をファイルに保存する

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/). を使用して空白ページを追加してください。
1. 変更されたドキュメントを[Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して出力パスに保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;



//Save PDF document
void SaveDocument(String path_infile, String path_outfile)
{
    // String for path name
    auto document = MakeObject<Document>(path_infile);
    // make some manipation, i.g add new empty page
    document->get_Pages()->Add();
    document->Save(path_outfile);
}
```

## PDF をストリームに保存する

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. 空白ページを [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/). で追加してください。
1. 書き込み可能なファイルストリームを [System::IO::File::OpenWrite()](https://reference.aspose.com/pdf/cpp/system.io/file/). で開いてください。
1. ストリームを [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). に渡してください。

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;


//Save PDF document to stream

void SaveDocumentStream(String path_infile, String path_outfile)
{
    auto document = MakeObject<Document>(path_infile);

    // make some manipation, i.g add new empty page
    document->get_Pages()->Add();

    auto fileStream = System::IO::File::OpenWrite(path_outfile);
    document->Save(fileStream);
}
```

## PDF/A-3u に変換して保存する

1. 入力の PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. [PdfFormatConversionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformatconversionoptions/) を [PdfFormat::PDF_A_3U](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/). で作成してください。
1. [Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/).でドキュメントを変換してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).で結果を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/PdfFormatConversionOptions.h>


using namespace System;

using namespace System;
using namespace Aspose::Pdf;


// Save PDF/A or PDF/X format

void SaveDocumentAsPDFx(String path_infile, String path_outfile)
{
    auto document = MakeObject<Document>(path_infile);
    auto options = MakeObject<PdfFormatConversionOptions>(Aspose::Pdf::PdfFormat::PDF_A_3U);
    document->Convert(options);
    document->Save(path_outfile);
}
```
