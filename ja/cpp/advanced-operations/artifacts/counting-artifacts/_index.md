---
title: C++ で PDF のページングアーティファクトをカウントする。
linktitle: アーティファクトのカウント
type: docs
weight: 40
url: /ja/cpp/counting-artifacts/
description: 最初の PDF ページで、Aspose.PDF for C++ を使用して透かし、背景、ヘッダー、フッターのページングアーティファクトをカウントする。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で PDF のページングアーティファクトをサブタイプごとにカウントする。
Abstract: 最初のページのアーティファクトコレクションをページングエントリにフィルタリングし、4つの標準サブタイプをカウントします。関数は存在しないサブタイプについては0を出力し、PDF を変更または保存しません。
---

最初のページのアーティファクトコレクションを検査し、透かし、背景、ヘッダー、フッターのサブタイプをカウントします。他のアーティファクトタイプやサブタイプはスキップされます。

入力 PDF は少なくとも 1 ページを含む必要があります。C++ SDK 用に Aspose.PDF を構成し、PDF を保存する例では書き込み可能な出力パスを使用してください。

## サブタイプ別にページネーションアーティファクトをカウントする

4 つのカウンタを初期化し、タイプが Pagination でないアーティファクトをスキップし、認識された各サブタイプのカウンタをインクリメントします。変更された PDF を保存せずにカウントを出力します。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). を使用して入力 PDF を開いてください。
1. 最初のページ [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) コレクションを反復処理する。
1. [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) をチェックし、Pagination 以外のアーティファクトをスキップする。
1. [Artifact::get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/)をオンにして、透かし、背景、ヘッダー、およびフッターをカウントしてください。
1. 4つのカウンターを出力してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <iostream>

void CountPdfArtifacts(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    int watermarks = 0, backgrounds = 0, headers = 0, footers = 0;
    for (auto& artifact : document->get_Pages()->idx_get(1)->get_Artifacts()) {
        if (artifact->get_Type() != Artifact::ArtifactType::Pagination) continue;
        switch (artifact->get_Subtype()) {
        case Artifact::ArtifactSubtype::Watermark: ++watermarks; break;
        case Artifact::ArtifactSubtype::Background: ++backgrounds; break;
        case Artifact::ArtifactSubtype::Header: ++headers; break;
        case Artifact::ArtifactSubtype::Footer: ++footers; break;
        default: break;
        }
    }
    std::cout << "Watermarks: " << watermarks << "\nBackgrounds: " << backgrounds
              << "\nHeaders: " << headers << "\nFooters: " << footers << std::endl;
}
```

## 関連するアーティファクトトピック

- [透かしの詳細を抽出](/pdf/ja/cpp/extract-watermarks/)
- [透かしを削除](/pdf/ja/cpp/remove-watermarks/)
- [背景を削除](/pdf/ja/cpp/remove-backgrounds/)
- [ヘッダーとフッターを削除](/pdf/ja/cpp/remove-headers-footers/)
- [PDF アーティファクトの操作](/pdf/ja/cpp/artifacts/)
