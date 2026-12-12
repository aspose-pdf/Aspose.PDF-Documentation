---
title: C++ の PDF 透かしアーティファクトを削除する
linktitle: 透かしを削除する
type: docs
weight: 90
url: /ja/cpp/remove-watermarks/
description: 最初の PDF ページから、Aspose.PDF for C++ を使用して透かしのページネーションアーティファクトのみを削除する。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で PDF の透かしページネーションアーティファクトを削除する
Abstract: ページネーションタイプと透かしサブタイプで最初のページのアーティファクトをフィルタリングし、マッチするエントリを削除します。通常のテキスト、画像、または注釈として表現された透かしはドキュメント内に残ります。
---

この例は、最初のページでページネーションタイプと透かしサブタイプを持つアーティファクトのみを削除します。通常のページテキスト、画像、または注釈として保存された可視透かしは PDF に残ります。他のページのアーティファクトはスキャンも変更もされません。

入力 PDF は少なくとも1ページ含んでいる必要があります。C++ SDK 用に Aspose.PDF を設定し、PDF を保存する例では書き込み可能な出力パスを使用してください。

## 透かしアーティファクトの削除

各一致する1ページ目のアーティファクトを削除する前に、Type と Subtype の両方を確認してください。逆方向のイテレーションは削除後にエントリがスキップされるのを防ぎます。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で入力 PDF を開いてください。
1. 最初のページの [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) コレクションを取得してください。
1. [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/) からインデックス 1 まで逆方向にイテレートする。
1. Pagination については [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/)、ウォーターマークについては [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) をご確認ください。
1. [ArtifactCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/delete/). で一致するものを削除してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で結果を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;


void DeleteWatermarkArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifacts = document->get_Pages()->idx_get(1)->get_Artifacts();
    for (int i = artifacts->get_Count(); i >= 1; --i) {
        auto artifact = artifacts->idx_get(i);
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            artifact->get_Subtype() == Artifact::ArtifactSubtype::Watermark) {
            artifacts->Delete(artifact);
        }
    }
    document->Save(outputFile);
}
```

## 関連するアーティファクトトピック

- [ウォーターマークの追加](/pdf/ja/cpp/add-watermarks/)
- [ウォーターマークの詳細を抽出](/pdf/ja/cpp/extract-watermarks/)
- [PDF アーティファクトの操作](/pdf/ja/cpp/artifacts/)
