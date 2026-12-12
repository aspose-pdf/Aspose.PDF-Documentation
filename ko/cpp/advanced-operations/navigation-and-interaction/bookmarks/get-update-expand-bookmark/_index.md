---
title: "C++에서 PDF 북마크 가져오기, 업데이트 및 확장"
linktitle: "북마크 가져오기, 업데이트 및 확장"
type: docs
weight: 20
url: /ko/cpp/get-update-and-expand-bookmark/
description: "Aspose.PDF for C++를 사용하여 북마크 제목, 스타일 및 페이지 번호 읽기, 하위 북마크 업데이트 및 상위 수준 개요 확장하기."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 개요 대상 검사 및 북마크 표시 업데이트"
Abstract: "Aspose.PDF for C++를 사용하여 북마크 속성 및 대상 페이지 번호 읽기. 예제에서는 첫 번째 하위 북마크를 업데이트하고 문서를 상위 수준 개요를 확장하여 표시하도록 구성합니다."
---

이 예제를 사용하여 개요 속성 검사 또는 기존 북마크 변경. 업데이트 예제는 최소 하나 이상의 하위 항목을 가진 첫 번째 상위 항목이 필요합니다.

파일을 저장하는 예제를 실행하기 전에 Aspose.PDF for C++ SDK를 구성하고 출력 디렉터리를 생성하세요. 스니펫은 프로젝트 실행기 헤더를 제외한 채 소스 포함, 함수 매개변수, 좌표 및 작업 설정을 그대로 유지합니다.

## 최상위 북마크 읽기

각 최상위 북마크의 제목, 기울임꼴 플래그, 볼드플래그 및 색상을 인쇄합니다.

1. 입력 파일 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 1부터 시작하는 [OutlineCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/) 인덱스를 반복합니다.
1. [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/)의 제목 및 스타일 속성을 읽고 인쇄합니다.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetBookmarks(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 1; i <= document->get_Outlines()->get_Count(); i++) {
        auto outlineItem = document->get_Outlines()->idx_get(i);
        std::cout << outlineItem->get_Title() << std::endl;
        std::cout << outlineItem->get_Italic() << std::endl;
        std::cout << outlineItem->get_Bold() << std::endl;
        std::cout << outlineItem->get_Color().ToString() << std::endl;
    }
}
```

## 하위 북마크 읽기

최상위 북마크 속성과 그 바로 아래 자식 북마크의 동일한 속성을 인쇄합니다. 예제는 더 깊은 수준으로 재귀하지 않습니다.

1. 입력 파일 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 문서 [Outlines](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_outlines/)를 반복합니다.
1. 각 [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/)를 읽어 제목과 스타일을 출력하세요.
1. 항목의 즉각적인 자식 항목들을 열거하고 그 속성을 출력하세요.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/Bookmarks.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetChildBookmarks(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 1; i <= document->get_Outlines()->get_Count(); i++) {
        auto outlineItem = document->get_Outlines()->idx_get(i);
        std::cout << outlineItem->get_Title() << std::endl;
        std::cout << outlineItem->get_Italic() << std::endl;
        std::cout << outlineItem->get_Bold() << std::endl;
        std::cout << outlineItem->get_Color().ToString() << std::endl;
        int count = outlineItem->get_Count();
        if (count > 0) {
            std::cout << "Child Bookmarks" << std::endl;
            for (int j = 1; j <= outlineItem->get_Count(); j++) {
                auto childOutlineItem = outlineItem->idx_get(j);
                std::cout << childOutlineItem->get_Title() << std::endl;
                std::cout << childOutlineItem->get_Italic() << std::endl;
                std::cout << childOutlineItem->get_Bold() << std::endl;
                std::cout << childOutlineItem->get_Color().ToString() << std::endl;
            }
        }
    }
}
```

## 책갈피 페이지 번호 읽기

PdfBookmarkEditor를 사용하여 책갈피를 추출하고 제목, 대상 페이지 및 동작을 인쇄합니다. 들여쓰기는 각 책갈피의 레벨(Level)에서 자동으로 구성됩니다.

1. [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/)를 생성하고 입력 PDF를 바인딩합니다.
1. [ExtractBookmarks()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/extractbookmarks/)를 호출하세요.
1. 각 [Bookmark](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/bookmark/)의 레벨, 제목, 페이지 번호 및 동작을 읽어 인쇄합니다.
1. [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/)를 닫으세요.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Facades/Bookmark.h>
#include <Aspose.PDF.Cpp/Facades/Bookmarks.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfBookmarkEditor.h>
#include <Aspose.PDF.Cpp/Page.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetBookmarkPageNumber(System::String inputFile)
{
    auto bookmarkEditor = MakeObject<PdfBookmarkEditor>();

    bookmarkEditor->BindPdf(inputFile);
    for (const auto& bookmark : bookmarkEditor->ExtractBookmarks()) {
        String levelSeparator = u"";
        for (int i = 0; i < bookmark->get_Level(); i++) {
            levelSeparator += u"----";
        }

        std::cout << levelSeparator << " Title: " << bookmark->get_Title() << std::endl;
        std::cout << levelSeparator << " Page Number: " << bookmark->get_PageNumber() << std::endl;
        std::cout << levelSeparator << " Page Action: " << bookmark->get_Action() << std::endl;
    }

    bookmarkEditor->Close();
}
```

## 하위 책갈피 업데이트

첫 번째 최상위 책갈피의 첫 번째 자식을 선택하고, 이를 'Updated Outline'로 이름을 바꾸며 굵은 글꼴과 기울임꼴 텍스트를 활성화합니다. 입력에는 해당 계층 구조가 포함되어 있어야 합니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)와 함께 여세요.
1. 문서 개요 트리에서 첫 번째 [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/)를 가져오세요.
1. [idx_get()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/idx_get/)를 사용하여 해당 자식 중 첫 번째를 선택하세요.
1. 자식의 제목, 기울임꼴 플래그, 굵은 글꼴 플래그를 설정하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void UpdateBookmarks(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto outline = document->get_Outlines()->idx_get(1);
    auto childOutline = outline->idx_get(1);
    childOutline->set_Title(u"Updated Outline");
    childOutline->set_Italic(true);
    childOutline->set_Bold(true);

    document->Save(outputFile);
}
```

## 최상위 책갈피 확장

문서 페이지 모드를 UseOutlines로 설정하고 각 최상위 책갈피를 열림 상태로 표시합니다. 본 예제는 모든 하위 항목에 대해 재귀적으로 Open을 설정하지 않습니다.

1. PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [Document::set_PageMode()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/set_pagemode/)를 UseOutlines로 설정하세요.
1. 최상위 [OutlineCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/)를 반복합니다.
1. 각 항목에 대해 [OutlineItemCollection::set_Open()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/set_open/)를 true로 설정하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)와 함께 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/DOM/PageMode.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExpandedBookmarks(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->set_PageMode(PageMode::UseOutlines);
    for (int i = 1; i <= document->get_Outlines()->get_Count(); i++) {
        auto item = document->get_Outlines()->idx_get(i);
        item->set_Open(true);
    }
    document->Save(outputFile);
}
```
