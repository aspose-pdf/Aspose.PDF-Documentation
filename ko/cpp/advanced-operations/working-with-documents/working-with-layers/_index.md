---
title: "C++에서 PDF 레이어 사용하기"
linktitle: "PDF 레이어 사용하기"
type: docs
weight: 70
url: /ko/cpp/working-with-layers/
description: "제공된 레이어 생성 예제를 검사하고, 첫 번째 PDF 페이지에서 Aspose.PDF for C++를 사용하여 레이어를 잠그고, 내보내고, 평면화하거나 병합합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 레이어 잠그기, 내보내기, 평면화 및 병합하기"
Abstract: "첫 번째 PDF 페이지에서 Aspose.PDF for C++를 사용하여 레이어를 검사하고 관리하는 방법을 알아봅니다. 예제를 통해 레이어 잠금, 내보내기, 평면화 및 병합 방법과 레이어 생성 예제를 소개합니다."
---

제공된 레이어 생성 예제를 검사하고, 첫 번째 PDF 페이지에서 Aspose.PDF for C++를 사용하여 레이어를 잠그고, 내보내고, 평면화하거나 병합합니다.

## 첫 번째 레이어 잠그기

1. 입력 파일 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 1페이지와 해당 레이어가 존재하는지 확인하세요.
1. 인덱스 0에 있는 첫 번째 [Layer](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/)를 선택하고 [Lock()](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/)를 호출하세요.
1. 결과를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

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

## 레이어를 별도 파일로 내보내기

첫 번째 페이지의 레이어만 내보내집니다. 확장자가 지정되지 않은 경우, 예제는 .pdf를 사용합니다.

1. 입력 파일 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 1페이지와 해당 레이어가 존재하는지 확인하세요.
1. 공급된 출력 경로에서 번호가 매겨진 출력 이름을 빌드합니다.
1. 각 [Layer](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/)에 대해 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/)을(를) 해당 출력 파일 이름을 사용하여 호출하세요.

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

## 첫 번째 레이어를 스트림으로 내보냅니다

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 1페이지와 해당 레이어가 존재하는지 확인하세요.
1. 쓰기 가능한 파일 스트림을 생성하세요.
1. 스트림을 사용하여 첫 번째 [Layer](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/)에 대해 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/)를 호출하세요.
1. 스트림을 닫으세요.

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

## 첫 번째 페이지의 레이어를 평면화합니다

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 페이지 1과 그 레이어들이 존재하는지 확인하세요.
1. 레이어 컬렉션을 배열로 복사하세요.
1. 스냅샷 내의 모든 [Layer](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/)에 대해 [Flatten(true)](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/)를 호출하세요.
1. 결과를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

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

## 첫 번째 페이지의 레이어를 병합합니다

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 페이지 1과 그 레이어들이 존재하는지 확인하세요.
1. [MergeLayers()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)를 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)에서 이름 LayerNew로 호출하세요.
1. 결과를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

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
