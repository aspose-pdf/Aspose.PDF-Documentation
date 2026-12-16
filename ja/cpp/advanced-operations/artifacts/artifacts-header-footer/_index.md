---
title: C++ で PDF ヘッダーとフッターのアーティファクトを追加します
linktitle: ヘッダーとフッターの追加
type: docs
weight: 70
url: /ja/cpp/artifacts-header-footer/
description: Aspose.PDF for C++ を使用して、最初の PDF ページにスタイル付きのヘッダーおよびフッター アーティファクトを追加します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で中央揃えの PDF ヘッダーおよびフッター文字列を追加する
Abstract: HeaderArtifact および FooterArtifact を使用して、ページ 1 に中央揃えのテキストを追加します。いずれの例も、14 ポイントの Arial フォントと海軍色のテキストを使用します。
---

`HeaderArtifact` および `FooterArtifact` を使用して、走り文字をページアーティファクトとして追加します。各例は最初のページのみを変更し、Arial フォントが利用可能であることを前提としています。

入力 PDF には少なくとも1ページが含まれている必要があります。C++ SDK 用に Aspose.PDF を設定し、PDF を保存する例では書き込み可能な出力パスを使用してください。

## ヘッダーアーティファクトの追加

1ページ目に中央揃えのテキスト「Sample Header」を追加します。

1. PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. [HeaderArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerartifact/) を作成し、そのテキストを設定してください。
1. その [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) を、 Arial、サイズ 14、ナビー色のテキストで構成してください。
1. [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) の水平配置を中央に設定してください。
1. [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/). を使用して、最初のページにアーティファクトを追加してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して結果を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <Aspose.PDF.Cpp/Artifacts/HeaderArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

void AddHeaderArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifact = MakeObject<HeaderArtifact>();
    artifact->set_Text(u"Sample Header");
    artifact->get_TextState()->set_FontSize(14);
    artifact->get_TextState()->set_Font(Aspose::Pdf::Text::FontRepository::FindFont(u"Arial"));
    artifact->get_TextState()->set_ForegroundColor(Color::get_Navy());
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Center);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## フッター アーティファクトの追加

中央揃えのテキスト「Sample Footer」を最初のページに追加します。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). を使用して入力 PDF を開いてください。
1. [FooterArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/footerartifact/) を作成し、そのテキストを設定してください。
1. その [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) を Arial、サイズ 14、海军色のテキストで設定してください。
1. [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) の水平配置を中央揃えに設定してください。
1. アーティファクトを最初のページに追加します（[ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/).）
1. 結果を保存します（[Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).）

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <Aspose.PDF.Cpp/Artifacts/FooterArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

void AddFooterArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifact = MakeObject<FooterArtifact>();
    artifact->set_Text(u"Sample Footer");
    artifact->get_TextState()->set_FontSize(14);
    artifact->get_TextState()->set_Font(Aspose::Pdf::Text::FontRepository::FindFont(u"Arial"));
    artifact->get_TextState()->set_ForegroundColor(Color::get_Navy());
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Center);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## 検査および除去ガイドを移動しました

<a id="delete-header-and-footer-artifacts"></a>

この操作については、[Remove Headers and Footers](/pdf/ja/cpp/remove-headers-footers/) を参照してください。

## 関連アーティファクト トピック

- [Remove Headers and Footers](/pdf/ja/cpp/remove-headers-footers/)
- [Work with PDF Artifacts](/pdf/ja/cpp/artifacts/)
