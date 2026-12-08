---
title: C++ で PDF の背景を追加する
linktitle: 背景を追加
type: docs
weight: 20
url: /ja/cpp/add-backgrounds/
description: 最初の PDF ページに画像または単色の背景を追加し、Aspose.PDF for C++ を使用して画像の不透明度を設定します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で PDF の背景アーティファクトを作成する
Abstract: 既存の PDF の最初のページに BackgroundArtifact オブジェクトを追加します。各例では、画像ストリームを使用するか、画像の不透明度を 0.5 に設定するか、DarkKhaki 背景色を適用します。
---

`BackgroundArtifact` を使用して、ページコンテンツの背後に画像または単色を追加します。すべての3つの例はページ1を変更します。画像ストリームは、ドキュメントが保存されるまで生きている状態を維持してください。

入力 PDF には、少なくとも1ページを含める必要があります。C++ SDK の Aspose.PDF を設定し、PDF を保存するサンプルについては、書き込み可能な出力パスを使用してください。

## 背景画像を追加

画像をストリームとして開き、それを最初のページの背景として使用します。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). を使用して入力 PDF を開いてください。
1. imageFile をファイルストリームとして開いてください。
1. [BackgroundArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/). を作成してください。
1. ストリームに [set_BackgroundImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/set_backgroundimage/). を割り当てる
1. [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/). を使用してアーティファクトを最初のページに追加してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して結果を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <Aspose.PDF.Cpp/Artifacts/BackgroundArtifact.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>

void AddBackgroundImageToPdf(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto imageStream = System::IO::File::OpenRead(imageFile);
    auto artifact = MakeObject<BackgroundArtifact>();
    artifact->set_BackgroundImage(imageStream);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
    imageStream->Close();
}
```

## 背景画像の不透明度の設定

不透明度0.5で画像背景を追加する。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 画像ファイルを開いてファイルストリームとして処理し、[BackgroundArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/).を作成してください。
1. [set_BackgroundImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/set_backgroundimage/).でその画像を設定してください。
1. [Artifact::set_Opacity()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/set_opacity/).で不透明度を0.5に設定してください。
1. [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/).で最初のページにアーティファクトを追加してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).で結果を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/BackgroundArtifact.h>

#include <system/io/file.h>
#include <system/io/file_stream.h>

using namespace System;
using namespace Aspose::Pdf;

void AddBackgroundImageWithOpacityToPdf(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto imageStream = System::IO::File::OpenRead(imageFile);
    auto artifact = MakeObject<BackgroundArtifact>();
    artifact->set_BackgroundImage(imageStream);
    artifact->set_Opacity(0.5);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## 背景色の追加

ダークカーキの背景を、PDF カラーを直接使用して作成します。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). を使用して、入力の PDF を開いてください。
1. [BackgroundArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/). を作成してください。
1. [set_BackgroundColor()](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/set_backgroundcolor/) を介して、[Color](https://reference.aspose.com/pdf/cpp/aspose.pdf/color/). を使用してダークカーキを設定してください。
1. [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/). を使用して、アーティファクトを最初のページに追加してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して結果を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/BackgroundArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>

using namespace System;
using namespace Aspose::Pdf;

void AddBackgroundColorToPdf(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifact = MakeObject<BackgroundArtifact>();
    artifact->set_BackgroundColor(Color::get_DarkKhaki());
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## 検査と削除ガイドを移動しました

<a id="remove-background-artifacts"></a>

この操作については [Remove Backgrounds](/pdf/ja/cpp/remove-backgrounds/) を参照してください。

## 関連するアーティファクトのトピック

- [Remove Backgrounds](/pdf/ja/cpp/remove-backgrounds/)
- [作業する PDF アーティファクト](/pdf/ja/cpp/artifacts/)
