---
title: C++ で PDF リンクを抽出
linktitle: リンクを抽出
type: docs
weight: 30
url: /ja/cpp/extract-links/
description: リンクアノテーションの位置を読み取り、Aspose.PDF for C++ を使用して最初の PDF ページからウェブ先の URI を抽出します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で PDF リンク矩形とウェブ先を読み取る
Abstract: Aspose.PDF for C++ を使用して最初のページ上の LinkAnnotation オブジェクトを検査します。1 つの例はリンク位置を出力し、別の例は GoToURIAction オブジェクトをフィルタリングしてそのウェブ先を出力します。
---

これらの読み取り専用サンプルは最初のページを検査し、結果を出力します。すべてのページをスキャンしたり、変更された PDF を保存したりはしません。

これらの例を実行する前に、C++ SDK 用の Aspose.PDF を設定してください。スニペットはソースのインクルード、関数パラメータ、座標、およびアクション設定を保持し、プロジェクトランナーのヘッダーは省略されています。

## リンク注釈の位置を読み取る

ページ1を検査し、各リンク注釈のページインデックスと矩形を出力します。この例ではリンクの表示テキストは抽出しません。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で入力 PDF を開いてください。
1. 最初のページの [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/). を反復処理する
1. [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) でフィルタリングし、一致するオブジェクトを [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/). にキャストする
1. ページインデックスと各[LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/).の矩形を印刷してください。

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LinkAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void ExtractLinkAnnotation(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (const auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Link && System::ExplicitCast<LinkAnnotation>(annotation)) {
            auto linkAnnotation = System::ExplicitCast<LinkAnnotation>(annotation);
            std::cout << "Page: " << linkAnnotation->get_PageIndex()
            << ", location: " << linkAnnotation->get_Rect()->ToString() << std::endl;
        }
    }
}
```

## ウェブ参照先の抽出

ページ1のリンクを検査し、アクションがGoToURIActionであるもののみを印刷（各URIおよびページインデックスを含む）。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). を使用して入力 PDF を開いてください。
1. 最初のページ [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) を [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/) オブジェクトでフィルターします。
1. アクションを [GoToURIAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotouriaction/). にチェックし、キャストします。
1. [get_URI()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotouriaction/get_uri/) から URI を印刷し、リンクページのインデックスを表示してください。

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LinkAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToURIAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void ExtractHyperlinks(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (const auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Link && System::ExplicitCast<LinkAnnotation>(annotation)) {
            auto linkAnnotation = System::ExplicitCast<LinkAnnotation>(annotation);
            if (System::ExplicitCast<GoToURIAction>(linkAnnotation->get_Action())) {
                auto action = System::ExplicitCast<GoToURIAction>(linkAnnotation->get_Action());
                std::cout << "Page " << linkAnnotation->get_PageIndex() << ", URI:" << action->get_URI() << std::endl;
            }
        }
    }
}
```
