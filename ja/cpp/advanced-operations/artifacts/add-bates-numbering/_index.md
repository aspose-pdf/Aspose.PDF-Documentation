---
title: C\\u002B\\u002B で PDF に Bates 番号を追加する
linktitle: Bates 番号を追加する
type: docs
weight: 10
url: /ja/cpp/add-bates-numbering/
description: Aspose.PDF for C++ を使用して、直接またはページング API を介して 6 桁の Bates 番号を適用する。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で PDF ページにシーケンシャルベーツ識別子を適用する
Abstract: 共有ベーツNArtifact を設定し、AddBatesNumbering または AddPagination で適用します。提供された C++ の例では、すべてのドキュメントページに番号を付ける前に、2 ページの空白ページが追加されます。
---

ベーツ番号付けはページに連続した識別子を割り当てます。C++ の追加例の両方では、ページ全体に番号を付ける前に、入力ドキュメントに 2 ページの空白ページが追加されます。この動作は、既存のページに番号を付ける Python の例とは異なります。

共有ヘルパーは、`000001`から始まる6桁の番号を設定し、プレフィックスやサフィックスはなく、右下配置とします。これを`bates-artifact.h`として、加算の例のいずれか隣接に保存してください。SDKを設定し、書き込み可能な出力パスを選択します。

## 共有Batesアーティファクトの設定

以下のヘルパーをbates-artifact.hとして加算の例隣接に保存します。このファイルは、1から始まる6桁の番号、文書全体のすべてのページ、プレフィックスやサフィックスなし、右下配置、明示的な余白を設定します。

1. [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/).を作成してください。
1. そのページ範囲とサブセットを[PaginationArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/paginationartifact/)プロパティで設定してください。
1. 数値の桁数、開始番号、プレフィックス、サフィックスを[BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/).に設定してください。
1. [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) のプロパティを使用して配置と余白を設定してください。

```cpp
#pragma once
#include <Aspose.PDF.Cpp/Artifacts/BatesNArtifact.h>
#include <Aspose.PDF.Cpp/Artifacts/Pagination/Subset.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>

inline System::SharedPtr<Aspose::Pdf::BatesNArtifact> CreateBatesArtifact()
{
    using namespace Aspose::Pdf;
    auto artifact = System::MakeObject<BatesNArtifact>();
    artifact->set_StartPage(1);
    artifact->set_EndPage(0);
    artifact->set_Subset(Subset::All);
    artifact->set_NumberOfDigits(6);
    artifact->set_StartNumber(1);
    artifact->set_Prefix(u"");
    artifact->set_Suffix(u"");
    artifact->set_ArtifactVerticalAlignment(VerticalAlignment::Bottom);
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Right);
    artifact->set_RightMargin(72);
    artifact->set_LeftMargin(72);
    artifact->set_TopMargin(36);
    artifact->set_BottomMargin(36);
    return artifact;
}
```

## Bates番号付けを直接追加します

空白ページを2ページ追加し、共有されたBatesアーティファクトをドキュメントページに適用します。

1. PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/). を使用して2ページを追加します。
1. 構成された [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/). を取得するには CreateBatesArtifact() を呼び出してください。
1. [PageCollectionExtensions::AddBatesNumbering()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollectionextensions/addbatesnumbering/). を使用して適用してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して結果を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include "bates-artifact.h"
#include <Aspose.PDF.Cpp/Artifacts/Pagination/PageCollectionExtensions.h>

void AddBatesNArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 0; i < 2; ++i) {
        document->get_Pages()->Add();
    }
    auto artifact = CreateBatesArtifact();
    PageCollectionExtensions::AddBatesNumbering(document->get_Pages(), artifact);
    document->Save(outputFile);
}
```

## ページングでベーツ番号付けの追加

同じヘルパーを使用しますが、Bates アーティファクトを PaginationArtifact オブジェクトのコレクションとして AddPagination() に渡します。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). を使用して入力の PDF を開いてください。
1. [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/). を使用して2ページを追加します。
1. CreateBatesArtifact() を呼び出し、結果を [PaginationArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/paginationartifact/) オブジェクトのリストに追加してください。
1. ドキュメントページのコレクションに対して [PageCollectionExtensions::AddPagination()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollectionextensions/addpagination/) を呼び出してください。
1. 結果を [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include "bates-artifact.h"
#include <Aspose.PDF.Cpp/Artifacts/Pagination/PageCollectionExtensions.h>
#include <Aspose.PDF.Cpp/Artifacts/PaginationArtifact.h>
#include <system/collections/list.h>

void AddBatesNArtifactPagination(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 0; i < 2; ++i) {
        document->get_Pages()->Add();
    }
    auto artifact = CreateBatesArtifact();
    auto artifacts = MakeObject<System::Collections::Generic::List<SharedPtr<PaginationArtifact>>>();
    artifacts->Add(artifact);
    PageCollectionExtensions::AddPagination(document->get_Pages(), artifacts);
    document->Save(outputFile);
}
```

## 検査および削除ガイドを移動しました

<a id="delete-bates-numbering"></a>

この操作については、[Bates番号付けの削除](/pdf/ja/cpp/remove-bates-numbering/) を参照してください。

## 関連するアーティファクトのトピック

- [ Bates番号付けを削除 ](/pdf/ja/cpp/remove-bates-numbering/)
- [ PDF アーティファクトの操作 ](/pdf/ja/cpp/artifacts/)
