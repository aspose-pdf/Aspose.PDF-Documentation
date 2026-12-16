---
title: "C++におけるインポートおよびエクスポート注釈"
linktitle: "インポートおよびエクスポート注釈"
type: docs
weight: 80
url: /ja/cpp/import-export-annotations/
description: "PDF の最初のページから注釈をコピーし、Aspose.PDF for C++ を使用して新しい PDF 文書に貼り付けます。"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++ における PDF 注釈の文書間移動"
Abstract: "既存の PDF の最初のページから注釈をコピーし、Aspose.PDF for C++ を使用して新しい PDF 文書に貼り付ける方法を学びます。この例では、宛先ページを作成し、AnnotationCollection::Add を使用して各ソース注釈を追加し、結果を保存します。"
---

Aspose.PDF for C++では、PDFドキュメント間でページのアノテーション コレクションを通じてアノテーションを転送できます。以下の例では、既存のPDFの最初のページから新しいドキュメント内のページへアノテーションをコピーしています。

## PDF 間での注釈のコピー

ImportExport関数は、ソースPDFのパスと出力PDFのパスを受け取ります。この関数は空の宛先ページを作成し、Add(annot, true)を使用してソースのアノテーションをコピーします。true引数はアノテーションを移動ではなくコピーすることを要求します。

この例ではアノテーションのみを転送します。ソースページのテキスト、画像、その他のページコンテンツはコピーされません。入力PDFには少なくとも1ページが含まれている必要があります。

1. ソースPDFを[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)で開いてください。
1. 宛先[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)を作成してください。
1. [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) を、[PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) を使用して宛先ドキュメントに追加してください。
1. は [PageCollection::idx_get()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/idx_get/) を通じて最初のソースページを取得してください。
1. はソースページの [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) コレクションを繰り返し処理します。
1. は各注釈を [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/) を使用して宛先ページにコピーし、isCopy 引数として true を渡してください。
1. は [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) を使用して宛先の PDF を保存してください。

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::ImportExport {

    void ImportExport(System::String inputFile, System::String outputFile)
    {
        auto sourceDocument = MakeObject<Document>(inputFile);
        auto destinationDocument = MakeObject<Document>();
        auto page = destinationDocument->get_Pages()->Add();
        for (auto& annot : sourceDocument->get_Pages()->idx_get(1)->get_Annotations()) {
            page->get_Annotations()->Add(annot, true);
        }
        destinationDocument->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::ImportExport
```
