---
title: PDFページのスタンプをC++で追加
linktitle: ページスタンプ
type: docs
weight: 130
url: /ja/cpp/page-stamps-in-the-pdf-file/
description: Aspose.PDF for C++を使用して、別のPDFの最初のページを、対象PDFの最初のページの背景スタンプとして使用します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++でソースPDFページを背景としてオーバーレイ
Abstract: Aspose.PDF for C++を使用して、PdfPageStampで別のPDFの最初のページを対象ドキュメントの最初のページ上にオーバーレイする方法を学びます。このスタンプは背景モードを使用し、新しいページを挿入することなくページコンテンツを追加します。
---

Aspose.PDF for C++を使用して、別のPDFの最初のページを、対象PDFの最初のページの背景スタンプとして使用します。

## 別のPDFからページをスタンプ押印

両方のPDFには少なくとも1ページが含まれている必要があります。これは、対象ドキュメントに別のページを追加するのではなく、ページコンテンツをオーバーレイします。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. ページスタンプファイルからページ番号1の [PdfPageStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfpagestamp/) を作成してください。
1. バックグラウンドモードを有効にする
1. 対象ページ1で [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) を呼び出してください。
1. 結果を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/PdfPageStamp.h>

using namespace System;
using namespace Aspose::Pdf;

void AddPageStamp(System::String inputFile, System::String pageStampFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto pageStamp = MakeObject<PdfPageStamp>(pageStampFile, 1);
    pageStamp->set_Background(true);
    document->get_Pages()->idx_get(1)->AddStamp(pageStamp);
    document->Save(outputFile);
}
```
