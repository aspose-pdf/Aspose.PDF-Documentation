---
title: C++でPDFファイルをマージする
linktitle: PDFファイルをマージする
type: docs
weight: 50
url: /ja/cpp/merge-pdf/
description: C++でAspose.PDFを使用して、PDFファイルを2つ1つのドキュメントにページを追加することで統合する。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++でPDFドキュメントをページを追加して2つに統合する
Abstract: Aspose.PDF for C++を使用してPDFファイルを2つマージする方法を学びましょう。両方のドキュメントを開き、2番目のドキュメントのページを1番目のドキュメントに追加して、統合されたPDFを保存します。
---

関連するPDFファイルを、それぞれのページコレクションを追加することで1つのドキュメントに統合します。

## 2つのPDFドキュメントをマージする

1. 入力ファイルを[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)オブジェクトとして開いてください。
1. [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/). を使用して、2 番目のドキュメントのページを最初のドキュメントに追加します。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して結果を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;


void MergeDocuments(String inputDir, String outputFile) {
	auto inputFile1 = System::IO::Path::Combine(inputDir, u"sample1.pdf");
	auto inputFile2 = System::IO::Path::Combine(inputDir, u"sample2.pdf");
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    document1->get_Pages()->Add(document2->get_Pages());
    document1->Save(outputFile);
}
```
