---
title: C++ で PDF のヘッダーおよびフッターのアーティファクトを削除する
linktitle: ヘッダーおよびフッターを削除する
type: docs
weight: 110
url: /ja/cpp/remove-headers-footers/
description: Aspose.PDF for C++ を使用して、最初の PDF ページからページ付け関連のアーティファクト（ヘッダーまたはフッター形式）を削除する。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で PDF のヘッダーおよびフッターに関するページ付けアーティファクトを削除する
Abstract: 最初のページに存在する、アーティファクト分類が「ページ付け」かつサブタイプが「ヘッダー」または「フッター」であるアーティファクトを削除します。本例では、これらのアーティファクト以外の分類や通常のページ内容は保持されます。
---

本例ではページ1のみを処理し、「ページ付け」かつ「ヘッダー」または「フッター」サブタイプのアーティファクトを削除します。ヘッダーまたはフッターに見えただけのテキスト、画像、注釈は、このフィルターの対象外となります。

入力 PDF は少なくとも1ページを含んでいる必要があります。C++ SDK の Aspose.PDF を設定し、PDF を保存する例では書き込み可能な出力パスを使用してください。

## ヘッダーとフッターのアーティファクトを削除

最初のページからヘッダーおよびフッターのページャー（pagination）アーティファクトの両方を削除します。他のアーティファクトの種類とサブタイプは、コレクションに残されます。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 最初のページ [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) コレクションを取得してください。
1. [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/) からインデックス1まで後方向に反復処理を行ってください。
1. [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) を確認してPagination（ページ分割）を、[get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) を確認してHeader（ヘッダー）またはFooter（フッター）を設定してください。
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


void DeleteHeaderFooterArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifacts = document->get_Pages()->idx_get(1)->get_Artifacts();
    for (int i = artifacts->get_Count(); i >= 1; --i) {
        auto artifact = artifacts->idx_get(i);
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            (artifact->get_Subtype() == Artifact::ArtifactSubtype::Header
                || artifact->get_Subtype() == Artifact::ArtifactSubtype::Footer)) {
            artifacts->Delete(artifact);
        }
    }
    document->Save(outputFile);
}
```

## 関連するアーティファクトのトピック

- [ヘッダーとフッターの追加](/pdf/ja/cpp/artifacts-header-footer/)
- [ PDF アーティファクトの操作](/pdf/ja/cpp/artifacts/)
