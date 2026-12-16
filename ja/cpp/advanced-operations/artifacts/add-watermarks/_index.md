---
title: C++ で PDF のウォーターマーク アーティファクトを追加する
linktitle: ウォーターマークの追加
type: docs
weight: 30
url: /ja/cpp/add-watermarks/
description: Aspose.PDF for C++ を使用して、スタイル付きのテキスト ウォーターマーク アーティファクトを最初の PDF ページに追加する。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ でスタイル付きテキストのウォーターマーク アーティファクトを配置する
Abstract: 太字の Arial フォント、60度の回転、不透明度 0.2 を持つ中央配置の WatermarkArtifact を作成します。C++ の例では、それを最初のページのコンテンツの背面に配置しています。
---

`WatermarkArtifact` を使用してページ 1 にテキスト ウォーターマークを追加します。この例では Arial を使用しているため、アプリケーションでそのフォントを利用可能にしてください。

入力の PDF は少なくとも1ページ含んでいる必要があります。Aspose.PDF を C++ SDK 用に設定し、PDF を保存するサンプルでは書き込み可能な出力パスを使用してください。

## テキスト透かしの追加

太字の72ポイントArial、テキスト色はBlueViolet、60度回転、0.2の不透明度で、中央揃えのWATERMARKを作成します。IsBackgroundはページコンテンツの背後に配置します。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). を使用して入力の PDF を開いてください。
1. Arial、サイズ、色、太字スタイルで [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) を設定してください。
1. [WatermarkArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/watermarkartifact/) を作成し、[Artifact::SetTextAndState()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/settextandstate/). を使用してテキストと状態を設定してください。
1. [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/).の水平および垂直配置を設定してください。
1. [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/).の回転、不透明度、およびIsBackgroundを設定してください。
1. [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/).を使用して、アーティファクトを最初のページに追加してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).を使用して結果を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <Aspose.PDF.Cpp/Artifacts/WatermarkArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

void AddWatermarkArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto state = MakeObject<Aspose::Pdf::Text::TextState>();
    state->set_FontSize(72);
    state->set_ForegroundColor(Color::get_BlueViolet());
    state->set_FontStyle(Aspose::Pdf::Text::FontStyles::Bold);
    state->set_Font(Aspose::Pdf::Text::FontRepository::FindFont(u"Arial"));
    auto artifact = MakeObject<WatermarkArtifact>();
    artifact->SetTextAndState(u"WATERMARK", state);
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Center);
    artifact->set_ArtifactVerticalAlignment(VerticalAlignment::Center);
    artifact->set_Rotation(60);
    artifact->set_Opacity(0.2);
    artifact->set_IsBackground(true);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## 検査および削除ガイドを移動しました

<a id="read-watermark-text-and-bounds"></a>

この操作については、[ウォーターマークの詳細を抽出する](/pdf/ja/cpp/extract-watermarks/)を参照してください。

<a id="delete-watermark-artifacts"></a>

この操作については、[Remove Watermarks](/pdf/ja/cpp/remove-watermarks/) を参照してください。

## 関連アーティファクト トピック

- [Extract Watermark Details](/pdf/ja/cpp/extract-watermarks/)
- [Remove Watermarks](/pdf/ja/cpp/remove-watermarks/)
- [Work with PDF Artifacts](/pdf/ja/cpp/artifacts/)
