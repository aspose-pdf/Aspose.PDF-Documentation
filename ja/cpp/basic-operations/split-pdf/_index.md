---
title: C++ で PDF ファイルを分割する
linktitle: PDF ファイルを分割する
type: docs
weight: 60
url: /ja/cpp/split-pdf/
description: C++ で PDF を単一ページの個別ファイルに分割する（Aspose.PDF を使用）
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で PDF の各ページを個別のファイルにエクスポートする
Abstract: PDF を個々の単一ページ文書に分割する方法を学ぶには、Aspose.PDF for C++ を使用します。ソースページを新しい文書にコピーし、固有のファイル名で保存し、ページエラーを報告しながら処理を続行します。
---

PDF の各ページを、レビューまたは追加処理用に個別のファイルにエクスポートします。

## PDF を単一ページのファイルに分割する

1. 入力された PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. インデックス 1 から [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/), を反復処理する
1. 各ページに対して空の [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成してください。
1. [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/). を使用して、ソースページを新しいドキュメントにコピーしてください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) を使用して、page_1.pdf などの一意の名前で各ドキュメントを保存してください。
1. ページの処理エラーを報告し、残りのページを続行してください。

```cpp
#include <system/io/path.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocument(String inputFile, String outputDir) {
    auto document = MakeObject<Document>(inputFile);
    try {
        
        for (int pageCount = 1; pageCount <= document->get_Pages()->get_Count(); pageCount++) {
            auto newDocument = MakeObject<Document>();
            try {
                auto page = document->get_Pages()->idx_get(pageCount);
                newDocument->get_Pages()->CopyPage(page);
                auto outputFile = System::IO::Path::Combine(outputDir, System::String::Format(u"page_{0}.pdf", pageCount));
                newDocument->Save(outputFile);
            }
            catch (std::exception& e) {
                std::cerr << e.what();
            }            
        }
    }
    catch (std::exception& e) {
        std::cerr << e.what();
    }
}
```
