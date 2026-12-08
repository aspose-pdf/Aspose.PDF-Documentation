---
title: PDF 文書をプログラムで作成する
linktitle: PDF を作成する
type: docs
weight: 10
url: /ja/cpp/create-document/
description: C++ で PDF 文書を作成し、ページとテキストを追加して、Aspose.PDF を使用して保存する。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ でテキストを含む PDF ページを生成する
Abstract: PDF ドキュメントの作成、ページの追加、および Aspose.PDF for C++ を使用した TextFragment の挿入方法を学びます。この例では、「Hello World!」というテキストを含む単一ページのドキュメントを保存します。
---

レポート、請求書、その他の生成されたドキュメント用に PDF ファイルをプログラムで作成する。

## PDF をテキストで作成する

1. 空の[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).を作成してください。
1. [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).を使用してドキュメントにページを追加してください。
1. 「Hello World!」を含む[TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)を作成してください。
1. テキスト断片をページの[Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/)コレクションに追加してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).で結果を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreatePDF(String path_outfile) {
    // Initialize document object
    auto document = MakeObject<Document>();
    // Add page
    auto page = document->get_Pages()->Add();

    // Add text to new page
    auto textFragment = MakeObject<TextFragment>(u"Hello World!");
    page->get_Paragraphs()->Add(textFragment);

    // Save updated PDF
    document->Save(path_outfile);
}
```
