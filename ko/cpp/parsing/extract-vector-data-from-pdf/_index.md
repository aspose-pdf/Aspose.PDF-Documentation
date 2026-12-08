---
title: "C++에서 PDF에서 벡터 그래픽 추출"
linktitle: "PDF에서 벡터 데이터 추출"
type: docs
weight: 80
url: /ko/cpp/extract-vector-data-from-pdf/
description: "Aspose.PDF for C++를 사용하여 벡터 그래픽 속성 검사 및 페이지 또는 요소 그래픽을 SVG로 내보내기."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 벡터 요소 검사 및 SVG 내보내기"
Abstract: "GraphicsAbsorber를 사용하여 Aspose.PDF for C++에서 그래픽 요소의 경계, 위치, 연산자 수를 검사하는 방법을 학습하세요. 예제에서는 페이지 그래픽 또는 선택된 요소를 SVG로 내보내고 직렬화된 요소 콘텐츠를 결합하는 방법을 설명합니다."
---

Aspose.PDF for C++를 사용하여 벡터 그래픽 속성 검사 및 페이지 또는 요소 그래픽을 SVG로 내보내기.

## 그래픽 요소 검사

문서 1쪽에서 감지된 그래픽의 경계, 위치 및 연산자 개수를 기록합니다.

1. 입력 파일 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 형식으로 여세요.
1. [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/)를 생성하고 1쪽으로 이동하세요.
1. 해당 [GraphicElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/) 컬렉션을 반복합니다.
1. 사각형(Rectangle), 위치(Position), 연산자 개수를 읽으세요.
1. 보고서를 출력 파일에 저장하세요.

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>
#include <system/text/string_builder.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;
using namespace System;

void ExtractGraphicsElements(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<GraphicsAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    auto text = MakeObject<System::Text::StringBuilder>();
    int index = 1;
    for (auto& element : absorber->get_Elements()) {
        text->Append(u"Element ")->Append(index)
            ->Append(u": Rectangle = ")
            ->Append(element->get_Rectangle())
            ->Append(u", Position = ")
            ->Append(element->get_Position())
            ->Append(u", Operators = ")
            ->Append(element->get_Operators()->get_Count())
            ->Append(u"\n");
        index++;
    }
    System::IO::File::WriteAllText(outputFile, text->ToString());
}
```

## 페이지 벡터 그래픽을 SVG로 저장합니다

문서 1쪽에서 벡터 그래픽을 내보내려 시도합니다.

이 예제는 메서드의 반환 값을 검사하지 않습니다. 출력을 사용하기 전에 내보내기 성공 여부를 확인하십시오.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 첫 번째 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)를 선택하세요.
1. [TrySaveVectorGraphics()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)를 호출하여 출력 경로를 지정하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void SaveVectorGraphicsToSvg(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    page->TrySaveVectorGraphics(outputFile);
}
```

## 그래픽 요소를 별도의 SVG 파일로 저장합니다

흡수된 각 그래픽 요소를 하위 경로 디렉터리의 파일로 내보냅니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/)를 사용하여 1페이지를 방문하세요.
1. 하위 경로 출력 디렉터리를 생성하세요.
1. [GraphicElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/) 컬렉션을 반복합니다.
1. [SaveToSvg()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/)를 고유한 하위 경로_N.svg 파일 이름과 함께 호출하세요.

```cpp
#include <system/io/directory.h>
#include <system/io/path.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;
using namespace System;

void ExtractSubpathsToSvgs(System::String inputFile, System::String outputDir)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<GraphicsAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));
    auto subpathsDir = System::IO::Path::Combine(outputDir, u"subpaths");
    System::IO::Directory::CreateDirectory_(subpathsDir);

    int index = 1;
    for (auto& element : absorber->get_Elements()) {
        element->SaveToSvg(System::IO::Path::Combine(subpathsDir, u"subpath_" + System::ObjectExt::ToString(index) + u".svg"));
        index++;
    }
}
```

## 그래픽 요소를 하나의 SVG로 결합합니다

흡수된 요소의 직렬화된 콘텐츠에서 SVG 문서를 빌드합니다.

도우미는 누락된 SVG 태그를 확인하지만 문자열 기반 추출 도우미입니다. 래퍼 속성을 병합하지 않으며 네임스페이스 및 ID 충돌을 해결하지 않습니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/)로 페이지 1을 방문하세요.
1. StringBuilder 내에 SVG 루트 요소를 생성하세요.
1. 각 [GraphicElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/)를 [SaveToSvg()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/)로 직렬화합니다.
1. extractSvgContent()를 사용하여 외부 SVG 래퍼를 제거하세요.
1. 내부 콘텐츠를 추가하고, SVG 루트를 닫은 후 출력 파일을 작성합니다.

```cpp
#include <system/io/file.h>
#include <system/text/string_builder.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;
using namespace System;

String extractSvgContent(String svgData);

void ExtractListOfElementsToSingleImage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<GraphicsAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    auto svg = MakeObject<System::Text::StringBuilder>();

    svg->Append(u"<svg xmlns=\"http://www.w3.org/2000/svg\">\n");
    for (auto& element : absorber->get_Elements()) {
        auto svgData = element->SaveToSvg();
        auto svgContent = extractSvgContent(svgData);
        svg->Append(svgContent)->Append(u"\n");
    }
    svg->Append(u"</svg>\n");
    System::IO::File::WriteAllText(outputFile, svg->ToString());
}

String extractSvgContent(String svgData) {
    if (svgData == String::Empty) {
        throw std::invalid_argument("SVG content must not be empty");
    }

    auto openingTagStart = svgData->IndexOf(u"<svg");
    if (openingTagStart < 0) {
        throw std::invalid_argument("SVG opening tag was not found");
    }

    auto openingTagEnd = svgData->IndexOf('>', openingTagStart);
    if (openingTagEnd < 0) {
        throw std::invalid_argument("SVG opening tag is not closed");
    }

    if (svgData->Substring(openingTagStart, openingTagEnd - openingTagStart).TrimEnd()->EndsWith(u"/")) {
        return String::Empty;
    }

    auto closingTagStart = svgData->LastIndexOf(u"</svg>");
    if (closingTagStart < openingTagEnd) {
        throw std::invalid_argument("SVG closing tag was not found");
    }

    return svgData->Substring(openingTagEnd + 1, closingTagStart - openingTagEnd - 1);
}
```

## 선택한 벡터 요소를 저장합니다

컬렉션 인덱스로 선택된 요소를 내보내며, 선택적으로 XForm 배치에서 수행합니다.

요청된 요소가 존재하지 않을 경우 이 함수는 출력을 생성하지 않을 수 있습니다. 이러한 컬렉션 인덱스는 1부터 시작하는 페이지 인덱스와 무관합니다.

1. 입력 파일 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/)를 사용하여 1페이지를 방문하세요.
1. 그래픽스 컬렉션에 둘 이상의 요소가 포함되어 있는지 확인하세요.
1. 인덱스 1에 있는 요소를 선택하세요.
1. 요소가 [XFormPlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/xformplacement/)인 경우, 중첩된 요소가 존재하면 인덱스 2의 요소를 내보냅니다.
1. 그렇지 않으면, 선택한 [GraphicElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/)를 [SaveToSvg()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/)로 내보냅니다.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>
#include <Aspose.PDF.Cpp/Vector/Model/XFormPlacement.h>

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;
using namespace System;

void ExtractSingleVectorElement(System::String inputFile, System::String outputFile) {
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page = document->get_Pages()->idx_get(1);

    graphicsAbsorber->Visit(page);
    if (graphicsAbsorber->get_Elements()->get_Count() > 1) {
        auto xformPlacement = graphicsAbsorber->get_Elements()->idx_get(1);
        if (xformPlacement->Is(XFormPlacement::Type())) {
            auto placement = System::ExplicitCast<XFormPlacement>(xformPlacement);
            if (placement->get_Elements()->get_Count() > 2) {
                placement->get_Elements()->idx_get(2)->SaveToSvg(outputFile);
            }
        }
        else {
            xformPlacement->SaveToSvg(outputFile);
        }
    }
}
```
