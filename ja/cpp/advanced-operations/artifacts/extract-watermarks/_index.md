---
title: C++ で PDF の透かしの詳細を抽出する
linktitle: 透かしの詳細を抽出する
type: docs
weight: 50
url: /ja/cpp/extract-watermarks/
description: Aspose.PDF for C++ を使用して、最初の PDF ページ上の透かしページネーションアーティファクトのテキストと矩形を読み取ります。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で PDF の透かしテキストと境界を検査する
Abstract: 最初の PDF ページ上の透かしアーティファクトのプロパティを読み取ります。この例では、透かしサブタイプを持つページネーションアーティファクトのテキストと境界矩形を出力します。
---

この例はページ 1 のみを検査します。透かし画像をエクスポートしたり、別個の PDF を作成したりするのではなく、一致する透かしアーティファクトのプロパティを出力します。

入力 PDF は少なくとも1ページ含んでいる必要があります。C++ SDK 用に Aspose.PDF を設定し、PDF を保存する例では書き込み可能な出力パスを使用してください。

## 透かしテキストと境界を読み取ります

最初のページのページネーションアーティファクトに一致するテキストと境界を出力します。フィルタは Watermark サブタイプのみを選択します。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). を使用して入力 PDF を開いてください。
1. 最初のページで [Page::get_Artifacts()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) を反復処理します。
1. [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) と [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/). を使用してフィルタリングしてください。
1. [Artifact::get_Text()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_text/) および [get_Rectangle()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_rectangle/). を印刷してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <iostream>
#include <Aspose.PDF.Cpp/Rectangle.h>

void ExtractWatermarkFromPdf(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& artifact : document->get_Pages()->idx_get(1)->get_Artifacts()) {
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            artifact->get_Subtype() == Artifact::ArtifactSubtype::Watermark) {
            std::cout << artifact->get_Text() << " " << artifact->get_Rectangle()->ToString() << std::endl;
        }
    }
}
```

## 関連するアーティファクトのトピック

- [透かしの追加](/pdf/ja/cpp/add-watermarks/)
- [透かしの削除](/pdf/ja/cpp/remove-watermarks/)
- [PDF アーティファクトの操作](/pdf/ja/cpp/artifacts/)
