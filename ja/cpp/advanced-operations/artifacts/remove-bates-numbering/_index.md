---
title: PDF ベーツ番号付けを C++ で削除する
linktitle: ベーツ番号付けを削除する
type: docs
weight: 100
url: /ja/cpp/remove-bates-numbering/
description: Aspose.PDF for C++ を使用して、ドキュメントページコレクションからベーツ番号付けを削除する。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ の PDF ページからベーツ識別子を削除する
Abstract: すべてのドキュメントページを PageCollectionExtensions::DeleteBatesNumbering に渡し、結果を保存してください。操作は任意のページ番号テキストではなく、ベーツ番号付けを対象とします。
---

ドキュメント全体のページコレクションを DeleteBatesNumbering() に渡してください。最初のページのアーティファクト例とは異なり、この関数はドキュメント全体のベーツ番号付けを処理します。

SDK を構成し、書き込み可能な出力パスを選択します。

## ベーツ・ナンバリングの削除

ページコレクション拡張メソッドを使用してベーツ・ナンバリングを削除します。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. ドキュメントのページを [PageCollectionExtensions::DeleteBatesNumbering()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollectionextensions/deletebatesnumbering/). に渡してください。
1. 結果を [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <Aspose.PDF.Cpp/Artifacts/Pagination/PageCollectionExtensions.h>

void DeleteBatesNumbering(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    PageCollectionExtensions::DeleteBatesNumbering(document->get_Pages());
    document->Save(outputFile);
}
```

## 関連するアーティファクトのトピック

- [バーツ番号付けを追加](/pdf/ja/cpp/add-bates-numbering/)
- [PDF アーティファクトの操作](/pdf/ja/cpp/artifacts/)
