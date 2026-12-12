---
title: "C++에서 벡터 그래픽 작업하기"
linktitle: "벡터 그래픽 작업하기"
type: docs
weight: 110
url: /ko/cpp/working-with-vector-graphics/
description: "GraphicsAbsorber와 PDF를 사용하여 Aspose.PDF for C++ 페이지 간에 벡터 그래픽을 검사, 이동, 제거 및 복사합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 GraphicsAbsorber를 사용하여 PDF 벡터 요소를 검사하고 수정하기"
Abstract: "GraphicsAbsorber를 사용하여 Aspose.PDF for C++에서 벡터 요소 및 해당 연산자를 PDF 페이지에서 검사합니다. 예제는 요소를 이동시키고, 위치 필터를 사용하여 제거하며, 개별 또는 컬렉션 기반의 방법으로 그래픽을 새 페이지로 복사합니다."
---

Aspose.PDF for C++는 기존 PDF 내의 벡터 그래픽을 검사하고 수정하기 위한 [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) 클래스를 제공합니다. 페이지를 방문하여 그래픽 요소를 가져온 후, 해당 속성을 검사하고 위치를 변경하거나 제거하거나 다른 페이지로 복사할 수 있습니다.

아래 예제는 첫 번째 페이지를 대상으로 작동하므로 입력 PDF에는 최소한 하나의 페이지가 포함되어 있어야 합니다. 각 함수는 입력 PDF 경로를 인수로 받으며, 문서를 수정하는 예제는 출력 PDF 경로도 추가로 받습니다. 스니펫을 사용하기 전에 Aspose.PDF for C++ SDK를 설정하세요.

## 벡터 그래픽 검사

그래픽 흡수기(GraphicsAbsorber)는 선택한 페이지에서 그래픽 요소를 읽어옵니다. 이 예제는 각 요소의 원본 페이지 번호, 위치 및 연산자 수를 출력합니다. 수정된 PDF을 저장하거나 그래픽을 별도 파일로 내보내지는 않습니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 사용하여 입력 PDF을 여세요.
1. [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/)을 생성하고 첫 번째 페이지에 대해 [Visit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/visit/)를 호출하세요.
1. [GraphicsAbsorber::get_Elements()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/get_elements/)을 반복 처리합니다.
1. [GraphicElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/)의 원본 페이지, 위치 및 연산자를 읽어 값을 출력하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>
#include <system/collections/list.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void UsingGraphicsAbsorber(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page = document->get_Pages()->idx_get(1);
    graphicsAbsorber->Visit(page);
    for (auto element : graphicsAbsorber->get_Elements())
    {
        std::cout << "Page Number: " << element->get_SourcePage()->get_Number() << std::endl;
        std::cout << "Position: (" << element->get_Position()->get_X() << ", "
                  << element->get_Position()->get_Y() << ")" << std::endl;
        std::cout << "Number of Operators: " << element->get_Operators()->get_Count() << std::endl;
    }
}
```

## 벡터 그래픽 이동

첫 번째 페이지에서 추출된 모든 그래픽 요소를 X 좌표에 150을 더하고 Y 좌표에서 10을 빼서 이동시킵니다. 예제는 흡수기를 통해 변경 사항을 일괄 처리한 후 저장합니다.

1. PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/)를 생성하고 첫 번째 페이지에서 [Visit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/visit/)를 호출하세요.
1. 요소를 변경하기 전에 [GraphicsAbsorber::SuppressUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/suppressupdate/)를 호출하세요.
1. 각 [GraphicElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/) 위치를 읽으세요.
1. [set_Position()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/set_position/)와 이동된 좌표를 포함하는 [Point](https://reference.aspose.com/pdf/cpp/aspose.pdf/point/)를 사용하여 새 위치를 설정하세요.
1. [GraphicsAbsorber::ResumeUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/resumeupdate/)를 호출하여 대기 중인 업데이트를 적용하세요.
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 결과를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void MoveGraphics(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page = document->get_Pages()->idx_get(1);
    graphicsAbsorber->Visit(page);
    graphicsAbsorber->SuppressUpdate();
    for (auto element : graphicsAbsorber->get_Elements())
    {
        auto position = element->get_Position();
        element->set_Position(MakeObject<Point>(position->get_X() + 150, position->get_Y() - 10));
    }
    graphicsAbsorber->ResumeUpdate();
    document->Save(outputFile);
}
```

## 벡터 그래픽 제거

### 개별 요소 제거

사각형(70, 248, 170, 252)을 정의하고, Position이 Rectangle::Contains(position, false)를 통과하는 요소를 제거하세요. 이는 위치 기반 필터이며, 전체 그래픽이 사각형 내부에 존재하거나 사각형과 교차하는지 테스트하지 않습니다.

1. PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/)를 생성하고 첫 번째 페이지에서 [Visit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/visit/)를 호출하세요.
1. 대상 [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/)를 생성하세요.
1. 요소를 변경하기 전에 [GraphicsAbsorber::SuppressUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/suppressupdate/)를 호출하세요.
1. [Rectangle::Contains()](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/contains/)를 사용해 각 요소 위치를 확인하세요.
1. 일치하는 요소에서 [GraphicElement::Remove()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/remove/)를 호출하세요.
1. 보류 중인 업데이트를 적용하기 위해 [GraphicsAbsorber::ResumeUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/resumeupdate/)를 호출하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void RemoveGraphicsMethod1(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page = document->get_Pages()->idx_get(1);
    auto rectangle = MakeObject<Rectangle>(70, 248, 170, 252, true);
    graphicsAbsorber->Visit(page);
    graphicsAbsorber->SuppressUpdate();
    for (auto element : graphicsAbsorber->get_Elements())
    {
        if (rectangle->Contains(element->get_Position(), false))
        {
            element->Remove();
        }
    }
    graphicsAbsorber->ResumeUpdate();
    document->Save(outputFile);
}
```

### 요소 모음 삭제

동일한 위치 필터를 사용하여 일치하는 요소를 먼저 수집한 후, 해당 모음을 Page::DeleteGraphics()에 전달합니다. 이 버전은 페이지 Contents 모음을 통해 업데이트를 일괄 처리합니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/)를 생성하고 첫 번째 페이지에서 [Visit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/visit/)를 호출하세요.
1. [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) 및 빈 [GraphicElementCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelementcollection/)를 생성하세요.
1. [Rectangle::Contains()](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/contains/)를 사용하여 각 요소 위치를 테스트하고 일치하는 요소를 컬렉션에 추가하세요.
1. 페이지 Contents 컬렉션에서 [OperatorCollection::SuppressUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/suppressupdate/)를 호출하세요.
1. [Page::DeleteGraphics()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/deletegraphics/)를 사용하여 수집된 요소를 제거하세요.
1. 페이지 Contents 컬렉션에서 [OperatorCollection::ResumeUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/resumeupdate/)를 호출하세요.
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 결과를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void RemoveGraphicsMethod2(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page = document->get_Pages()->idx_get(1);
    auto rectangle = MakeObject<Rectangle>(70, 248, 170, 252, true);
    graphicsAbsorber->Visit(page);
    auto removedElements = MakeObject<GraphicElementCollection>();
    for (auto element : graphicsAbsorber->get_Elements())
    {
        if (rectangle->Contains(element->get_Position(), false))
        {
            removedElements->Add(element);
        }
    }
    page->get_Contents()->SuppressUpdate();
    page->DeleteGraphics(removedElements);
    page->get_Contents()->ResumeUpdate();
    document->Save(outputFile);
}
```

## 벡터 그래픽을 다른 페이지로 복사하기

### 요소를 개별적으로 추가하기

동일한 문서에 새 페이지를 추가하고, 첫 번째 페이지에서 각 그래픽 요소를 AddOnPage()를 사용하여 복사합니다. 입력 문서에 이미 여러 페이지가 포함되어 있는 경우, 새 페이지는 반드시 2페이지가 아닐 수 있습니다. 이 예제는 전체 소스 페이지가 아니라 추출된 그래픽을 복사합니다.

1. 입력 파일 PDF을 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 첫 번째 페이지를 가져오고, [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/)를 사용하여 대상 페이지를 추가하세요.
1. [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/)를 생성하고, 첫 번째 페이지에 대해 [Visit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/visit/)를 호출하세요.
1. 대상 페이지의 Contents 컬렉션에 [OperatorCollection::SuppressUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/suppressupdate/)를 호출하세요.
1. 추출된 요소들을 반복하면서, 대상 페이지에 대해 각각 [GraphicElement::AddOnPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/addonpage/)를 호출하세요.
1. 대상 페이지의 컨텐츠 모음에서 [OperatorCollection::ResumeUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/resumeupdate/)를 호출하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void AddToAnotherPageMethod1(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page1 = document->get_Pages()->idx_get(1);
    auto page2 = document->get_Pages()->Add();
    graphicsAbsorber->Visit(page1);
    page2->get_Contents()->SuppressUpdate();
    for (auto element : graphicsAbsorber->get_Elements())
    {
        element->AddOnPage(page2);
    }
    page2->get_Contents()->ResumeUpdate();
    document->Save(outputFile);
}
```

### 요소 컬렉션을 추가합니다

새 페이지를 추가하고 추출한 그래픽 요소 컬렉션을 AddGraphics()에 전달합니다. 이를 통해 각 요소에 대해 AddOnPage()를 개별적으로 호출하는 대신 컬렉션 기반의 대안을 제공합니다.

1. PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/)를 사용하여 대상 페이지를 추가하세요.
1. [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/)를 생성한 후 첫 번째 페이지에서 [Visit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/visit/)를 호출하세요.
1. 대상 페이지의 Contents 컬렉션에서 [OperatorCollection::SuppressUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/suppressupdate/)를 호출하세요.
1. 추출된 컬렉션을 [Page::AddGraphics()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addgraphics/)로 복사하세요.
1. 대상 페이지의 Contents 컬렉션에서 [OperatorCollection::ResumeUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/resumeupdate/)를 호출하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)와 함께 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void AddToAnotherPageMethod2(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page1 = document->get_Pages()->idx_get(1);
    auto page2 = document->get_Pages()->Add();
    graphicsAbsorber->Visit(page1);
    page2->get_Contents()->SuppressUpdate();
    page2->AddGraphics(graphicsAbsorber->get_Elements());
    page2->get_Contents()->ResumeUpdate();
    document->Save(outputFile);
}
```
