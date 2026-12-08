---
title: "C++에서 PDF 책갈피 추가 및 삭제"
linktitle: "책갈피 추가 및 삭제"
type: docs
weight: 10
url: /ko/cpp/add-and-delete-bookmark/
description: "Aspose.PDF for C++를 사용하여 책갈피 및 부모-자식 개요 계층 구조 생성 후, 하나 또는 모든 책갈피 삭제"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 책갈피 계층 구조 구축 및 제거"
Abstract: "OutlineItemCollection 및 OutlineCollection을 사용하여 PDF 책갈피 추가 및 삭제. 예제는 페이지 대상을 생성하고 부모-자식 계층 구조를 구성한 후 제목으로 책갈피 삭제 또는 전체 개요 트리 제거"
---

PDF 책갈피는 문서의 개요 트리에 있는 항목입니다. 이 예제들은 1페이지를 대상으로 하는 책갈피를 추가하고, 부모-자식 계층 구조를 구성한 후 개요 항목을 제거합니다.

파일 저장이 포함된 예제를 실행하기 전에 Aspose.PDF for C++ SDK를 설정하고 출력 디렉터리를 생성합니다. 코드 스니펫은 소스 포함 파일, 함수 매개변수, 좌표 및 동작 설정을 그대로 유지하며, 프로젝트 러너 헤더는 생략합니다.

## 책갈피 추가

1쪽을 대상으로 하는 볼드체, 이탤릭체 테스트 개요 책갈피 생성

1. 입력PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 열기
1. 문서 개요 트리 내에 [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) 생성
1. 제목, 이탤릭체 플래그, 볼드체 플래그 설정
1. 1쪽을 대상으로 하는 [GoToAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotoaction/) 할당
1. [OutlineCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/add/)으로(로) 항목 추가
1. 결과물을 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)으로(로) 저장

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToAction.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void AddBookmark(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto pdfOutline = MakeObject<OutlineItemCollection>(document->get_Outlines());
    pdfOutline->set_Title(u"Test Outline");
    pdfOutline->set_Italic(true);
    pdfOutline->set_Bold(true);
    pdfOutline->set_Action(MakeObject<GoToAction>(document->get_Pages()->idx_get(1)));

    document->get_Outlines()->Add(pdfOutline);
    document->Save(outputFile);
}
```

## 자식 북마크 추가

중첩된 자식 개요를 포함하는 부모 개요 생성. 이 예제에서는 각 항목에 대상이나 동작을 할당하지 않고 계층 구조를 구성합니다.

1. 입력PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 상위 및 하위 [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) 객체를 생성하세요.
1. 제목 및 텍스트 스타일을 설정하세요.
1. 하위 객체를 [OutlineItemCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/add/)를 사용하여 상위 객체에 추가하세요.
1. 상위 객체를 문서에 [Outlines](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_outlines/)를 사용하여 추가하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddChildBookmark(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto pdfOutline = MakeObject<OutlineItemCollection>(document->get_Outlines());
    pdfOutline->set_Title(u"Parent Outline");
    pdfOutline->set_Italic(true);
    pdfOutline->set_Bold(true);

    auto pdfChildOutline = MakeObject<OutlineItemCollection>(document->get_Outlines());
    pdfChildOutline->set_Title(u"Child Outline");
    pdfChildOutline->set_Italic(true);
    pdfChildOutline->set_Bold(true);

    pdfOutline->Add(pdfChildOutline);
    document->get_Outlines()->Add(pdfOutline);
    document->Save(outputFile);
}
```

## 제목으로 북마크 삭제

제목 기반 오버로드를 사용하여 'Child Outline'이라는 개요 항목을 삭제합니다.

1. PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)(으)로 여세요.
1. 문서 [Outlines](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_outlines/)를 가져오세요.
1. 자식 개요와 함께 [OutlineCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/delete/)를 호출하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void DeleteBookmark(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Outlines()->Delete(u"Child Outline");
    document->Save(outputFile);
}
```

## 모든 북마크를 삭제합니다

인수가 없는 Delete() 오버로드를 사용하여 문서 개요 항목을 제거합니다.

1. PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)(으)로 여세요.
1. 문서 개요 컬렉션에서 [OutlineCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/delete/)를 호출하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)와 함께 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void DeleteBookmarks(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Outlines()->Delete();
    document->Save(outputFile);
}
```
