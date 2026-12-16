---
title: C++ で PDF 背景アーティファクトを削除
linktitle: 背景を削除
type: docs
weight: 80
url: /ja/cpp/remove-backgrounds/
description: Aspose.PDF for C++ を使用して、最初の PDF ページから背景のページネーションアーティファクトを削除します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で背景ページネーションアーティファクトを削除
Abstract: ページ 1 からページネーションおよび背景として分類されたアーティファクトを削除します。例では、ドキュメントを保存する前にアーティファクト コレクションを逆方向にイテレートします。
---

この例は最初のページのみを処理し、タイプがページネーションでサブタイプが背景のアーティファクトを削除します。普通のページテキスト、画像、または注釈として保存された背景類似のコンテンツはこのフィルタの対象外です。

入力 PDF には、少なくとも1ページが含まれている必要があります。C++ SDK 用の Aspose.PDF を設定し、PDF を保存する例では、書き込み可能な出力パスを使用してください。

## 背景のアーティファクトを削除

ページ1から背景サブタイプを持つページ区切りアーティファクトを削除します。逆順の反復処理により、コレクションが縮小される際に項目がスキップされるのを回避します。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 最初のページ [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) コレクションを取得してください。
1. [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/) からインデックス 1 へ後方に繰り返します。
1. [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) を参照してページ分割、[get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) を参照して背景について確認してください。
1. [ArtifactCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/delete/). で一致するものを削除してください。
1. 結果を [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;


void RemoveBackground(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifacts = document->get_Pages()->idx_get(1)->get_Artifacts();
    for (int i = artifacts->get_Count(); i >= 1; --i) {
        auto artifact = artifacts->idx_get(i);
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            artifact->get_Subtype() == Artifact::ArtifactSubtype::Background) {
            artifacts->Delete(artifact);
        }
    }
    document->Save(outputFile);
}
```

## 関連するアーティファクトトピック

- [背景の追加](/pdf/ja/cpp/add-backgrounds/)
- [ PDF アーティファクトの操作](/pdf/ja/cpp/artifacts/)
