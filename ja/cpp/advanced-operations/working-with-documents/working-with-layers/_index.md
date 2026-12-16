---
title: C++ で PDF レイヤーを扱う
linktitle: PDF レイヤーを扱う
type: docs
weight: 70
url: /ja/cpp/working-with-layers/
description: 提供されたレイヤー作成サンプルを検査し、Aspose.PDF for C++ を使用して最初の PDF ページ上のレイヤーをロック、エクスポート、フラット化、またはマージします。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で PDF レイヤーをロック、エクスポート、フラット化、マージします。
Abstract: Aspose.PDF for C++ を使用して、最初の PDF ページ上のレイヤーを検査および管理する方法を学びます。例では、ロック、エクスポート、フラット化、マージの操作とレイヤー作成サンプルが示されています。
---

提供されたレイヤー作成サンプルを検査し、C++ 用の Aspose.PDF を使用して最初の PDF ページ上のレイヤーをロック、エクスポート、フラット化、またはマージします。

## 最初のレイヤーをロックする

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. ページ1とそのレイヤーが存在することを確認してください。
1. インデックス0の最初の [Layer](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/) を選択し、[Lock()](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/). を呼び出してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で結果を保存してください。

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Layers/Layer.h>

using namespace System;
using namespace Aspose::Pdf;

void LockLayer(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    if (document->get_Pages()->get_Count() == 0) {
        Console::WriteLine(u"No pages found in the document.");
        return;
    }
    auto page = document->get_Pages()->idx_get(1);
    auto layers = page->get_Layers();
    if (layers == nullptr || layers->get_Count() == 0) {
        Console::WriteLine(u"No layers found in the document.");
        return;
    }

    layers->idx_get(0)->Lock();
    document->Save(outputFile);
    Console::WriteLine(u"Layer locked successfully. File saved at {0}", outputFile);
}
```

## レイヤーを個別のファイルにエクスポートする

最初のページのレイヤーのみがエクスポートされます。拡張子が指定されない場合、例では .pdf を使用します。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. ページ1とそのレイヤーが存在することを確認してください。
1. 供給された出力パスから番号付きの出力名を生成します。
1. 各 [Layer](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/) に対して、出力ファイル名を使用して [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/) を呼び出してください。

```cpp
#include <system/console.h>

#include <system/io/path.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Layers/Layer.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractLayers(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    if (document->get_Pages()->get_Count() == 0) {
        Console::WriteLine(u"No layers found in the document.");
        return;
    }
    auto page = document->get_Pages()->idx_get(1);
    auto layers = page->get_Layers();
    if (layers == nullptr || layers->get_Count() == 0) {
        Console::WriteLine(u"No layers found in the document.");
        return;
    }

    const auto directory = System::IO::Path::GetDirectoryName(outputFile);
    const auto root = System::IO::Path::GetFileNameWithoutExtension(outputFile);
    auto extension = System::IO::Path::GetExtension(outputFile);
    if (extension.IsEmpty()) {
        extension = u".pdf";
    }
    int index = 1;
    for (auto layer : layers) {
        auto layerOutputFile = System::IO::Path::Combine(directory,
            String::Format(u"{0}{1}{2}", root, index, extension));
        layer->Save(layerOutputFile);
        Console::WriteLine(u"Layer {0} saved to {1}", index++, layerOutputFile);
    }
}
```

## 最初のレイヤーをストリームにエクスポートする

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. ページ1とそのレイヤーが存在することを確認してください。
1. 書き込み可能なファイルストリームを作成してください。
1. ストリームを使用して、最初の [Layer](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/) に対して [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/) を呼び出してください。
1. ストリームを閉じてください。

```cpp
#include <system/console.h>
#include <system/collections/list.h>
#include <system/io/file_stream.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Layers/Layer.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractLayersStream(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    if (document->get_Pages()->get_Count() == 0) {
        Console::WriteLine(u"No layers found in the document.");
        return;
    }
    auto page = document->get_Pages()->idx_get(1);
    auto layers = page->get_Layers();
    if (layers == nullptr || layers->get_Count() == 0) {
        Console::WriteLine(u"No layers found in the document.");
        return;
    }

    auto stream = MakeObject<System::IO::FileStream>(
        outputFile, System::IO::FileMode::Create, System::IO::FileAccess::Write);
    layers->idx_get(0)->Save(stream);
    stream->Close();
    Console::WriteLine(u"Layer extracted to stream: {0}", outputFile);
}
```

## 最初のページのレイヤーをフラット化します

1. 入力の PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. ページ1とそのレイヤーが存在することを確認してください。
1. レイヤーコレクションを配列にコピーしてください。
1. スナップショット内のすべての[Layer](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/)に対して[Flatten(true)](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/)を呼び出してください。
1. 結果を[Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).で保存してください。

```cpp
#include <system/console.h>
#include <system/collections/list.h>
#include <system/array.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Layers/Layer.h>

using namespace System;
using namespace Aspose::Pdf;

void FlattenLayers(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    if (document->get_Pages()->get_Count() == 0) {
        Console::WriteLine(u"No layers found in the document.");
        return;
    }
    auto page = document->get_Pages()->idx_get(1);
    auto layers = page->get_Layers();
    if (layers == nullptr || layers->get_Count() == 0) {
        Console::WriteLine(u"No layers found in the document.");
        return;
    }

    // Copy the layer list because flattening can change the page's layers.
    auto snapshot = layers->ToArray();
    for (auto layer : snapshot) {
        layer->Flatten(true);
    }
    document->Save(outputFile);
    Console::WriteLine(u"Layers flattened successfully. File saved at {0}", outputFile);
}
```

## 最初のページでレイヤーを統合してください

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. ページ1とそのレイヤーが存在することを確認してください。
1. LayerNewという名前で[Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)において[MergeLayers()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)を実行してください。
1. 結果を[Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).で保存してください。

```cpp
#include <system/console.h>
#include <system/collections/list.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Layers/Layer.h>

using namespace System;
using namespace Aspose::Pdf;

void MergeLayers(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    if (document->get_Pages()->get_Count() == 0) {
        Console::WriteLine(u"No layers found in the document.");
        return;
    }
    auto page = document->get_Pages()->idx_get(1);
    auto layers = page->get_Layers();
    if (layers == nullptr || layers->get_Count() == 0) {
        Console::WriteLine(u"No layers found in the document.");
        return;
    }

    page->MergeLayers(u"LayerNew");
    document->Save(outputFile);
    Console::WriteLine(u"Layers merged successfully. File saved at {0}", outputFile);
}
```
