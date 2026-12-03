---
title: 在 C++ 中处理 PDF 图层
linktitle: 处理 PDF 图层
type: docs
weight: 70
url: /zh/cpp/working-with-layers/
description: 检查所提供的图层创建示例，并使用 Aspose.PDF for C++ 在第一个 PDF 页面上锁定、导出、平展或合并图层。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中锁定、导出、平展和合并 PDF 图层
Abstract: 了解如何使用 Aspose.PDF for C++ 检查和管理 PDF 第 1 页的图层。示例演示了锁定、导出、扁平化和合并图层，以及图层创建示例。
---

检查提供的图层创建示例，并使用 Aspose.PDF for C++ 对 C++ 的 PDF 第 1 页图层进行锁定、导出、扁平化或合并。

## 锁定第一层

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 检查第 1 页及其图层是否存在。
1. 选择第一个 [Layer](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/) 在索引 0 处并调用 [Lock()](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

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

## 将图层导出到单独的文件

仅导出第一页的图层。当未提供扩展名时，示例使用 .pdf。

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 检查第 1 页及其图层是否存在。
1. 根据提供的输出路径构建编号的输出名称。
1. 对每个 [Layer](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/) 调用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/)，使用其输出文件名。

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

## 将第一层导出到流

1. 将输入 PDF 打开为一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 检查第 1 页及其图层是否存在。
1. 创建一个可写文件流。
1. 在第一个 [Layer](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/) 上调用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/)，并使用该流。
1. 关闭流。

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

## 将首页的图层合并

1. 打开输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 检查第 1 页及其图层是否存在。
1. 将图层集合复制到数组中。
1. 对快照中的每个 [Layer](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/) 调用 [Flatten(true)](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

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

## 合并第一页的图层

1. 将输入 PDF 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 检查第 1 页及其图层是否存在。
1. 在 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) 上调用 [MergeLayers()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)，名称为 LayerNew。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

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
