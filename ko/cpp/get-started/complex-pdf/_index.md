---
title: "C++로 이미지, 텍스트 및 표를 포함하는 PDF 생성"
linktitle: "복잡한 PDF 생성"
type: docs
weight: 30
url: /ko/cpp/complex-pdf-example/
description: "Aspose.PDF for C++를 사용하여 이미지, 스타일이 적용된 제목 및 문단, 두 컬럼 표가 포함된 PDF 구축."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++ PDF에서 이미지, 스타일이 적용된 텍스트 및 표 결합"
Abstract: "Aspose.PDF for C++를 사용하여 이미지, 중앙 정렬된 제목, 설명 텍스트 및 서식이 적용된 시간표를 포함하는 PDF 생성. 예제에서는 표 테두리, 셀 패딩, 헤더 색상, 열 개의 샘플 출발 시간을 구성합니다."
---

ComplexExample 함수는 이미지, 제목, 설명 텍스트 및 두 컬럼 표를 새로운 PDF에 결합합니다. 해당 함수의 배차 제목 및 출발 시간은 샘플 콘텐츠입니다.

Aspose.PDF for C++ SDK 설정 및 Arial, Times New Roman, Helvetica를 사용 가능하도록 구성합니다. imageFile로 이미지 경로를, outputFile로 쓰기 가능한 PDF 경로를 지정합니다.

## 문서 콘텐츠 구축

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/)를 포함한 페이지를 추가하세요.
1. [Page::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addimage/)를 사용하여 [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/)(20, 730, 120, 830)로 imageFile을 추가하세요.
1. Arial 폰트 크기 24pt, 중앙 정렬, 위치(130, 720)로 제목 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)를 생성하세요.
1. 페이지 [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) 컬렉션에 제목을 추가하세요.
1. Times New Roman 폰트 크기 14pt, 왼쪽 정렬로 설명 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)를 생성한 후 페이지에 추가하세요.
1. 너비가 각각 200단위인 두 컬럼으로 구성된 [Table](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/)를 생성하세요.
1. 표 및 셀 테두리를 [BorderInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/)로 설정하고, 패딩을 [MarginInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/margininfo/)로 설정하며, 기본 셀 폰트를 [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/)로 설정하세요.
1. [Rows::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/rows/add/)를 통해 테이블에 머리글 행을 추가하고, ‘Departs City’ 및 ‘Departs Island’ 셀을 포함시킨 후 회색 배경과 흰회색(WhiteSmoke) 텍스트를 적용하세요.
1. [Rows](https://reference.aspose.com/pdf/cpp/aspose.pdf/rows/) 및 [Cells](https://reference.aspose.com/pdf/cpp/aspose.pdf/cells/)를 통해 데이터 행 10개를 추가하되, 06:00부터 시작하여 각 셀 다음에 30분씩 증가시킵니다.
1. [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) 컬렉션에 해당 테이블을 페이지에 추가하세요.
1. PDF를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/Position.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ComplexExample(String imageFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->AddImage(imageFile, MakeObject<Rectangle>(20, 730, 120, 830));
    auto header = MakeObject<TextFragment>(u"New ferry routes in Fall 2029");
    header->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
    header->get_TextState()->set_FontSize(24);
    header->set_HorizontalAlignment(HorizontalAlignment::Center);
    header->set_Position(MakeObject<Position>(130, 720));
    page->get_Paragraphs()->Add(header);
    auto description = MakeObject<TextFragment>(u"Visitors must buy tickets online and tickets are limited to 5,000 per day. "
        u"Ferry service is operating at half capacity and on a reduced schedule. Expect lineups.");
    description->get_TextState()->set_Font(FontRepository::FindFont(u"Times New Roman"));
    description->get_TextState()->set_FontSize(14);
    description->set_HorizontalAlignment(HorizontalAlignment::Left);
    page->get_Paragraphs()->Add(description);
    auto table = MakeObject<Table>();
    table->set_ColumnWidths(u"200 200");
    table->set_Border(MakeObject<BorderInfo>(BorderSide::Box, 1.0f, Color::get_DarkSlateGray()));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::Box, 0.5f, Color::get_Black()));
    table->set_DefaultCellPadding(MakeObject<MarginInfo>(4.5, 4.5, 4.5, 4.5));
    table->get_Margin()->set_Bottom(10);
    table->get_DefaultCellTextState()->set_Font(FontRepository::FindFont(u"Helvetica"));
    auto row = table->get_Rows()->Add();
    for (const auto& title : {u"Departs City", u"Departs Island"}) {
        auto cell = row->get_Cells()->Add(title);
        cell->set_BackgroundColor(Color::get_Gray());
        cell->get_DefaultCellTextState()->set_ForegroundColor(Color::get_WhiteSmoke());
    }
    int minutes = 6 * 60;
    for (int index = 0; index < 10; ++index) {
        row = table->get_Rows()->Add();
        for (int column = 0; column < 2; ++column, minutes += 30) {
            row->get_Cells()->Add(String::Format(u"{0:D2}:{1:D2}", minutes / 60, minutes % 60));
        }
    }
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

ComplexExample(imageFile, outputFile) 실행 후 저장된 PDF를 검사하여 이미지 배치, 텍스트 서식 및 테이블 레이아웃을 확인합니다.
