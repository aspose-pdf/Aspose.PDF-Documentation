---
title: "C++에서 PDF에 테이블 추가하기"
linktitle: "테이블 추가"
type: docs
weight: 10
url: /ko/cpp/add-table-in-existing-pdf-document/
description: "C++으로PDF 테이블 셀 병합, 이미지, 테두리, 패딩 및 반복 헤더 생성하기"
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++으로 PDF 테이블 생성 및 서식 지정하기"
Abstract: "서식화된 셀, 이미지 및 LaTeX 스니펫으로 테이블 빌드. 열 크기 조정, 페이지 나누기 및 반복 행 또는 열 제어."
---

## 기본 테이블 생성

### 테이블 생성

생성된 PDF는 세 개의 열을 가진 표와 샘플 텍스트 10개 행을 포함합니다.

1. [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 페이지를 추가한 후 [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/)를 생성하세요.
2. [`BorderInfo`](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/)를 사용하여 표와 그 셀에 밝은 회색 테두리를 설정하세요.
3. [`Rows`](https://reference.aspose.com/pdf/cpp/aspose.pdf/rows/) 및 [`Cells`](https://reference.aspose.com/pdf/cpp/aspose.pdf/cells/)를 통해 텍스트 셀 3개씩으로 구성된 10개의 행 추가.
4. 페이지의 [`Paragraphs`](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) 컬렉션에 테이블 추가 후 PDF 저장.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>

using namespace System;
using namespace Aspose::Pdf;

void CreateTable(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 5, Color::get_LightGray()));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 5, Color::get_LightGray()));
    for (int rowCount = 0; rowCount < 10; rowCount++)
    {
        auto row = table->get_Rows()->Add();
        row->get_Cells()->Add(String(u"Column (") + String::Format(u"{0}", rowCount) + String(u", 1)"));
        row->get_Cells()->Add(String(u"Column (") + String::Format(u"{0}", rowCount) + String(u", 2)"));
        row->get_Cells()->Add(String(u"Column (") + String::Format(u"{0}", rowCount) + String(u", 3)"));
    }
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

### 표 셀에 이미지 추가

두 열로 구성된 표는 소스 파일 경로와 함께 50×50포인트 크기의 이미지 미리보기를 표시합니다.

1. 두 열의 [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/)를 생성하고 행을 추가하세요.
2. 입력 이미지 경로를 첫 번째 셀에 [`TextFragment`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)로 입력합니다.
3. 파일을 [`Image`](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/)에 로드하고, 너비와 높이를 50포인트로 설정한 후 두 번째 셀의 단락에 추가하세요.
4. 테이블을 페이지의 [`Paragraphs`](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) 컬렉션에 추가하고 PDF를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddImage(String inputFile, String outputFile)
{

    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    table->set_ColumnWidths(u"200 100");

    auto row = table->get_Rows()->Add();
    row->get_Cells()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(inputFile));
    auto image = MakeObject<Image>();
    image->set_File(inputFile);
    image->set_FixWidth(50);
    image->set_FixHeight(50);
    row->get_Cells()->Add()->get_Paragraphs()->Add(image);

    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);

}
```

### SVG 이미지를 테이블에 추가합니다

각 파일에 자체 행과 경로, 미리보기를 제공하여 PDF 내에 SVG 카탈로그를 구축합니다.

1. 세 개의 지정된 SVG 파일이 포함된 디렉터리를 입력 경로로 지정하세요.
2. 두 열의 [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/)를 생성하고 각 파일마다 행을 추가하세요.
3. 첫 번째 셀에 파일 경로를 추가하고, 두 번째 셀에 [`Image`](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/)와 `Svg` 파일 유형 및 고정된 크기를 가진 요소를 추가하세요.
4. 테이블을 페이지의 [`Paragraphs`](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) 컬렉션에 추가하고 PDF를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/ImageFileType.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <system/io/path.h>
#include <vector>
#include <initializer_list>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddSvgImage(String inputFile, String outputFile)
{
    std::vector<String> imageFiles;
    for (const auto &name : {u"genetic-algorithm-svgrepo-com.svg", u"genetic-research-svgrepo-com.svg",
                             u"gene-structure-svgrepo-com.svg"})
        imageFiles.push_back(System::IO::Path::Combine(inputFile, name));

    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    table->set_ColumnWidths(u"200 100");
    for (const auto &imageFile : imageFiles)
    {
        auto row = table->get_Rows()->Add();
        row->get_Cells()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(imageFile));
        auto image = MakeObject<Image>();
        image->set_FileType(ImageFileType::Svg);
        image->set_File(imageFile);
        image->set_FixWidth(50);
        image->set_FixHeight(50);
        row->get_Cells()->Add()->get_Paragraphs()->Add(image);
    }
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

### 행 및 열 병합

한 셀은 두 개의 열을 병합하고, 다른 셀은 두 개의 행을 병합하여 셀을 병합하는 두 가지 방법을 보여줍니다.

1. 다섯 개의 행과 네 개의 열 레이아웃을 가진 [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/)를 생성하세요.
2. 두 번째 행에서 두 개의 열을 병합하려면 [`Cell::set_ColSpan()`](https://reference.aspose.com/pdf/cpp/aspose.pdf/cell/set_colspan/)를 사용하세요.
3. [`Cell::set_RowSpan()`](https://reference.aspose.com/pdf/cpp/aspose.pdf/cell/set_rowspan/)를 사용하여 네 번째와 다섯 번째 행을 연결하고, 다섯 번째 행을 채울 때 점유된 열을 건너뜁니다.
4. 페이지의 [`Paragraphs`](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) 컬렉션에 테이블을 추가하고 PDF를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>

using namespace System;
using namespace Aspose::Pdf;

void AddRowspanOrColspan(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 0.5f, Color::get_Black()));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 0.5f, Color::get_Black()));

    auto row1 = table->get_Rows()->Add();
    for (int cellCount = 1; cellCount < 5; cellCount++)
    {
        row1->get_Cells()->Add(String(u"Test 1") + String::Format(u"{0}", cellCount));
    }

    auto row2 = table->get_Rows()->Add();
    row2->get_Cells()->Add(u"Test 2 1");
    auto cell = row2->get_Cells()->Add(u"Test 2 2");
    cell->set_ColSpan(2);
    row2->get_Cells()->Add(u"Test 2 4");

    auto row3 = table->get_Rows()->Add();
    row3->get_Cells()->Add(u"Test 3 1");
    row3->get_Cells()->Add(u"Test 3 2");
    row3->get_Cells()->Add(u"Test 3 3");
    row3->get_Cells()->Add(u"Test 3 4");

    auto row4 = table->get_Rows()->Add();
    row4->get_Cells()->Add(u"Test 4 1");
    cell = row4->get_Cells()->Add(u"Test 4 2");
    cell->set_RowSpan(2);
    row4->get_Cells()->Add(u"Test 4 3");
    row4->get_Cells()->Add(u"Test 4 4");

    auto row5 = table->get_Rows()->Add();
    row5->get_Cells()->Add(u"Test 5 1");
    row5->get_Cells()->Add(u"Test 5 3");
    row5->get_Cells()->Add(u"Test 5 4");

    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

### 테이블 및 셀에 테두리 적용

더 두꺼운 외부 테두리가 셀 그리드를 감싸며, 하나의 셀은 텍스트 줄 바꿈이 비활성화된 상태로 텍스트를 표시합니다.

1. 세 열짜리 [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/)를 생성하여 페이지에 추가하세요.
2. [`BorderInfo`](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/)를 사용하여 1포인트 외곽 테두리와 0.1포인트 기본 셀 테두리를 설정하세요.
3. [`MarginInfo`](https://reference.aspose.com/pdf/cpp/aspose.pdf/margininfo/)를 사용하여 기본 셀 패딩을 설정하고, 두 행을 채운 후 첫 번째 행의 세 번째 [`Cell`](https://reference.aspose.com/pdf/cpp/aspose.pdf/cell/)에서 줄 바꿈을 비활성화하세요.
4. [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 출력PDF에 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddBorders(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    page->get_Paragraphs()->Add(table);
    table->set_ColumnWidths(u"50 50 50");
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 0.1f));
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1));
    table->set_DefaultCellPadding(MakeObject<MarginInfo>(5, 5, 5, 5));

    auto row1 = table->get_Rows()->Add();
    row1->get_Cells()->Add(u"col1");
    row1->get_Cells()->Add(u"col2");
    row1->get_Cells()->Add();
    row1->get_Cells()->idx_get(2)->get_Paragraphs()->Add(
        MakeObject<TextFragment>(u"col3 with large text string"));
    row1->get_Cells()->idx_get(2)->set_IsWordWrapped(false);

    auto row2 = table->get_Rows()->Add();
    row2->get_Cells()->Add(u"item1");
    row2->get_Cells()->Add(u"item2");
    row2->get_Cells()->Add(u"item3");
    document->Save(outputFile);
}
```

## 테이블 레이아웃 및 크기 조정

### 테이블 여백 및 셀 패딩 설정

테이블 여백은 테이블 주변의 공간을 제어하며, 셀 패딩은 셀 테두리와 콘텐츠 사이의 공간을 설정합니다.

1. 바깥 테두리와 셀 테두리를 가진 세 열 [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/)을(를) 생성하세요.
2. [`MarginInfo`](https://reference.aspose.com/pdf/cpp/aspose.pdf/margininfo/)을(를) 사용하여 외부 테이블 여백과 기본 셀 패딩을 개별적으로 설정하세요.
3. 두 행을 채우고 첫 번째 행의 세 번째 셀에서 줄 바꿈을 비활성화한 후 PDF을(를) 저장합니다.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddMarginsOrPadding(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    page->get_Paragraphs()->Add(table);
    table->set_ColumnWidths(u"50 50 50");
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 0.1f));
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1));
    table->set_DefaultCellPadding(MakeObject<MarginInfo>(5, 10, 5, 15));
    table->set_Margin(MakeObject<MarginInfo>(3, 3, 3, 3));

    auto row1 = table->get_Rows()->Add();
    row1->get_Cells()->Add(u"col1");
    row1->get_Cells()->Add(u"col2");
    row1->get_Cells()->Add();
    row1->get_Cells()->idx_get(2)->get_Paragraphs()->Add(
        MakeObject<TextFragment>(u"col3 with large text string"));
    row1->get_Cells()->idx_get(2)->set_IsWordWrapped(false);

    auto row2 = table->get_Rows()->Add();
    row2->get_Cells()->Add(u"item1");
    row2->get_Cells()->Add(u"item2");
    row2->get_Cells()->Add(u"item3");
    document->Save(outputFile);
}
```

### 열을 사용 가능한 너비에 맞춤

자동 열 크기 조정은 세 열 테이블을 사용 가능한 페이지 너비에 맞춥니다.

1. 페이지에 세 컬럼 [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/)를 추가하고 초기 컬럼 너비를 지정하세요.
2. [`ColumnAdjustment`](https://reference.aspose.com/pdf/cpp/aspose.pdf/columnadjustment/) 모드를 `AutoFitToWindow`로 설정하세요.
3. 테두리와 패딩을 설정하고, 두 행을 채운 후 PDF를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/ColumnAdjustment.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>

using namespace System;
using namespace Aspose::Pdf;

void AutoFit(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    page->get_Paragraphs()->Add(table);
    table->set_ColumnWidths(u"50 50 50");
    table->set_ColumnAdjustment(ColumnAdjustment::AutoFitToWindow);
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 0.1f));
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1));
    table->set_DefaultCellPadding(MakeObject<MarginInfo>(5, 5, 5, 5));

    auto row1 = table->get_Rows()->Add();
    row1->get_Cells()->Add(u"col1");
    row1->get_Cells()->Add(u"col2");
    row1->get_Cells()->Add(u"col3");
    auto row2 = table->get_Rows()->Add();
    row2->get_Cells()->Add(u"item1");
    row2->get_Cells()->Add(u"item2");
    row2->get_Cells()->Add(u"item3");
    document->Save(outputFile);
}
```

### 병합된 헤더와 반복되는 열 결합

색상이 지정된 헤더 셀은 넓은 테이블에서 여러 열에 걸쳐 확장되며, 이 테이블이 분할될 때 처음 두 열이 반복됩니다.

1. 페이지에 [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/)를 추가하고, 수직 분할을 구성한 후 처음 두 열을 반복하도록 설정하세요.
2. 셀에 기본 [`BorderInfo`](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/)를 설정하고, 두 개 또는 세 개의 열에 걸쳐 색상이 지정된 셀로 구성된 헤더를 빌드합니다.
3. 각각 17개의 셀을 가진 세 줄을 추가하고 PDF를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Table/VerticalBroken.h>

using namespace System;
using namespace Aspose::Pdf;

void AddTableHideBorders(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    table->set_Broken(TableBroken::Vertical);
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All));
    table->set_RepeatingColumnsCount(2);
    page->get_Paragraphs()->Add(table);

    auto row = table->get_Rows()->Add();
    auto cell = row->get_Cells()->Add(u"header 1");
    cell->set_ColSpan(2);
    cell->set_BackgroundColor(Color::get_LightGray());
    row->get_Cells()->Add(u"header 3");
    auto cell2 = row->get_Cells()->Add(u"header 4");
    cell2->set_ColSpan(2);
    cell2->set_BackgroundColor(Color::get_LightBlue());
    row->get_Cells()->Add(u"header 6");
    auto cell3 = row->get_Cells()->Add(u"header 7");
    cell3->set_ColSpan(2);
    cell3->set_BackgroundColor(Color::get_LightGreen());
    auto cell4 = row->get_Cells()->Add(u"header 9");
    cell4->set_ColSpan(3);
    cell4->set_BackgroundColor(Color::get_LightCoral());
    for (int i = 12; i < 18; i++)
    {
        row->get_Cells()->Add(String(u"header ") + String::Format(u"{0}", i));
    }

    for (int rowCounter = 0; rowCounter < 3; rowCounter++)
    {
        auto row1 = table->get_Rows()->Add();
        for (int i = 1; i < 18; i++)
        {
            row1->get_Cells()->Add(String(u"col ") + String::Format(u"{0}", rowCounter) + String(u", ") +
                                   String::Format(u"{0}", i));
        }
    }
    document->Save(outputFile);
}
```

### 표의 모서리를 둥글게 만듭니다

15포인트 반경은 PDF 표의 외부 모서리를 둥글게 만듭니다.

1. [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/)를 생성하고 [`BorderInfo`](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/)를 반경이 15포인트인 모서리 모양으로 구성하세요.
2. 표의 모서리 스타일을 `Round`로 설정하고 테두리를 할당합니다.
3. 각각 세 개의 셀을 가진 10줄을 추가하고 표를 페이지에 연결한 후 PDF를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderCornerStyle.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>

using namespace System;
using namespace Aspose::Pdf;

void CreateTableWithRoundCorner(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    auto borderInfo = MakeObject<BorderInfo>(BorderSide::All);
    borderInfo->set_RoundedBorderRadius(15);
    table->set_CornerStyle(BorderCornerStyle::Round);
    table->set_Border(borderInfo);
    for (int rowCount = 0; rowCount < 10; rowCount++)
    {
        auto row = table->get_Rows()->Add();
        row->get_Cells()->Add(String(u"Column (") + String::Format(u"{0}", rowCount) + String(u", 1)"));
        row->get_Cells()->Add(String(u"Column (") + String::Format(u"{0}", rowCount) + String(u", 2)"));
        row->get_Cells()->Add(String(u"Column (") + String::Format(u"{0}", rowCount) + String(u", 3)"));
    }
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

## 셀에 서식이 적용된 콘텐츠 추가

### 셀에 LaTeX 문단 추가

LaTeX 문단은 생성된 PDF 테이블의 셀 내에서 렌더링됩니다.

1. 연한 회색 외곽선 및 셀 테두리를 가진 [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/)를 생성하세요.
2. 9개의 행을 추가하고 각 3개의 셀에 [`TeXFragment`](https://reference.aspose.com/pdf/cpp/aspose.pdf/texfragment/)를 삽입하여 서식이 적용된 텍스트를 렌더링하세요.
3. 테이블을 페이지의 [`Paragraphs`](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) 컬렉션에 추가하고 PDF를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/TeXFragment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>

using namespace System;
using namespace Aspose::Pdf;

void AddLatexFragments(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();
	auto table = MakeObject<Table>();
	table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 0.5f, Color::get_LightGray()));
	table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 0.5f, Color::get_LightGray()));
	for (int rowCount = 1; rowCount < 10; rowCount++)
	{
		auto row = table->get_Rows()->Add();
		row->get_Cells()->Add()->get_Paragraphs()->Add(MakeObject<TeXFragment>(
			String(u"Column $\\mathbf{(") + String::Format(u"{0}", rowCount) + String(u", 1)}$")));
		row->get_Cells()->Add()->get_Paragraphs()->Add(
			MakeObject<TeXFragment>(String(u"Column \\tiny{(") +String::Format(u"{0}", rowCount) + String(u", 2)}$")));
		row->get_Cells()->Add()->get_Paragraphs()->Add(MakeObject<TeXFragment>(
			String(u"Column $\\underline{(") + String::Format(u"{0}", rowCount) + String(u", 3)}$")));
	}
	page->get_Paragraphs()->Add(table);
	document->Save(outputFile);
}
```

## 테이블 나누기 제어

### 시작 시 선택한 표 행을 새 페이지에서 시작합니다

두 단 열 표의 선택된 행이 새 페이지에서 시작됩니다.

1. 붉은 테두리를 가진 두 단 열 [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/)를 생성하세요.
2. 201개의 행을 채우고,[`Row::set_IsInNewPage()`](https://reference.aspose.com/pdf/cpp/aspose.pdf/row/set_isinnewpage/)를 10, 20, ..., 200 행 인덱스에서 호출합니다.
3. 표를 페이지의 [`Paragraphs`](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) 컬렉션에 추가하고 PDF를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void InsertPageBreak(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Red()));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, Color::get_Red()));
    table->set_ColumnWidths(u"100 100");
    for (int counter = 0; counter < 201; counter++)
    {
        auto row = MakeObject<Row>();
        table->get_Rows()->Add(row);
        row->get_Cells()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(
            String(u"Cell ") + String::Format(u"{0}", counter) + String(u", 0")));
        row->get_Cells()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(
            String(u"Cell ") + String::Format(u"{0}", counter) + String(u", 1")));
        if (counter % 10 == 0 && counter != 0)
        {
            row->set_IsInNewPage(true);
        }
    }
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

### 새 페이지에 두 번째 표를 시작합니다

가로 방향 PDF에서, 두 번째 표는 새 페이지에서 시작됩니다.

1. [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 문서 페이지를 가로 방향으로 설정하고, 여백을 37포인트로 설정한 후, 페이지를 추가하세요.
2. 고정 높이가 120행인 두 단순 [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/)를 추가한 후, 10행짜리 두 번째 테이블을 생성하세요.
3. 두 번째 테이블에서 [`BaseParagraph::set_IsInNewPage()`](https://reference.aspose.com/pdf/cpp/aspose.pdf/baseparagraph/set_isinnewpage/)를 호출하여 동일한 단락 컬렉션에 추가한 후, PDF를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTableOnNewPage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_PageInfo()->get_Margin()->set_Left(37);
    document->get_PageInfo()->get_Margin()->set_Right(37);
    document->get_PageInfo()->get_Margin()->set_Top(37);
    document->get_PageInfo()->get_Margin()->set_Bottom(37);
    document->get_PageInfo()->set_IsLandscape(true);

    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    table->set_ColumnWidths(u"50 100");
    for (int i = 1; i < 121; i++)
    {
        auto row = table->get_Rows()->Add();
        row->set_FixedRowHeight(15);
        row->get_Cells()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Content 1"));
        row->get_Cells()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Content 2"));
    }
    page->get_Paragraphs()->Add(table);

    auto table1 = MakeObject<Table>();
    table1->set_ColumnWidths(u"100 100");
    for (int i = 1; i < 11; i++)
    {
        auto row = table1->get_Rows()->Add();
        row->get_Cells()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Content 3"));
        row->get_Cells()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Content 4"));
    }
    table1->set_IsInNewPage(true);
    page->get_Paragraphs()->Add(table1);
    document->Save(outputFile);
}
```

### 헤더 행을 여러 페이지에 걸쳐 반복합니다

첫 번째 두 행은 헤더로 사용되며, 각 이어지는 페이지에 반복됩니다.

1. [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) 끊김 모드를 `Vertical`(으)로 설정하고 첫 두 행을 반복하도록 구성하세요.
2. [`TextState`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/)을(를) 사용하여 반복 행을 12점 크기의 빨간색 타임스 뉴 로만(Times New Roman) 글꼴로 서식 지정합니다. 런타임 환경에서 해당 글꼴이 사용 가능해야 합니다.
3. 배경색이 서로 다른 헤더 행 두 개를 추가한 후, 데이터 행 100개를 추가하세요.
4. 표를 페이지의 [`Paragraphs`](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) 컬렉션에 추가하고 PDF을(를) 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Table/VerticalBroken.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddRepeatingRows(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    table->set_Broken(TableBroken::Vertical);
    table->set_RepeatingRowsCount(2);
    auto textState = MakeObject<TextState>();
    textState->set_FontSize(12);
    textState->set_Font(FontRepository::FindFont(u"Times New Roman"));
    textState->set_ForegroundColor(Color::get_Red());
    table->set_RepeatingRowsStyle(textState);
    table->set_ColumnWidths(u"100 100 100");
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 0.5f, Color::get_Black()));
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1, Color::get_Black()));

    auto headerRow1 = table->get_Rows()->Add();
    headerRow1->get_Cells()->Add(u"Header 1-1");
    headerRow1->get_Cells()->Add(u"Header 1-2");
    headerRow1->get_Cells()->Add(u"Header 1-3");
    for (auto cell : headerRow1->get_Cells())
    {
        cell->set_BackgroundColor(Color::get_LightGray());
    }
    auto headerRow2 = table->get_Rows()->Add();
    headerRow2->get_Cells()->Add(u"Header 2-1");
    headerRow2->get_Cells()->Add(u"Header 2-2");
    headerRow2->get_Cells()->Add(u"Header 2-3");
    for (auto cell : headerRow2->get_Cells())
    {
        cell->set_BackgroundColor(Color::get_LightBlue());
    }
    for (int i = 1; i < 101; i++)
    {
        auto row = table->get_Rows()->Add();
        row->get_Cells()->Add(String(u"Data ") + String::Format(u"{0}", i) + String(u"-1"));
        row->get_Cells()->Add(String(u"Data ") + String::Format(u"{0}", i) + String(u"-2"));
        row->get_Cells()->Add(String(u"Data ") + String::Format(u"{0}", i) + String(u"-3"));
    }
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

### 표가 가로로 분할될 때 열을 반복합니다

광대 테이블이 가로 방향 A5 페이지에서 섹션으로 나누어질 때, 구성된 열이 반복됩니다.

1. 가로 방향 A5 페이지를 추가하고 [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/)를 `VerticalInSamePage` 브레이크 모드로 생성하세요.
2. `AutoFitToContent`를 사용하여 처음 다섯 열을 반복되도록 설정하세요.
3. 헤더 행과 데이터 행 다섯 줄에 걸쳐 17개의 열을 채우고, 반복되는 열을 색상으로 칠한 후 PDF를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/ColumnAdjustment.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/PageSize.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Table/VerticalBroken.h>

using namespace System;
using namespace Aspose::Pdf;

void AddRepeatingColumns(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->SetPageSize(PageSize::get_A5()->get_Height(), PageSize::get_A5()->get_Width());
    auto border = MakeObject<BorderInfo>(BorderSide::All, 0.5f, Color::get_LightGray());
    auto table = MakeObject<Table>();
    table->set_Broken(TableBroken::VerticalInSamePage);
    table->set_ColumnAdjustment(ColumnAdjustment::AutoFitToContent);
    table->set_RepeatingColumnsCount(5);
    table->set_Border(border);
    table->set_DefaultCellBorder(border);
    page->get_Paragraphs()->Add(table);

    auto row = table->get_Rows()->Add();
    for (int i = 1; i < 6; i++)
    {
        auto cell = row->get_Cells()->Add(String(u"header ") + String::Format(u"{0}", i));
        cell->set_BackgroundColor(Color::get_LightGray());
    }
    for (int i = 6; i < 18; i++)
    {
        row->get_Cells()->Add(String(u"header ") + String::Format(u"{0}", i));
    }

    for (int rowCounter = 1; rowCounter < 6; rowCounter++)
    {
        row = table->get_Rows()->Add();
        for (int i = 1; i < 6; i++)
        {
            auto cell = row->get_Cells()->Add(String(u"cell ") + String::Format(u"{0}", rowCounter) +
                                              String(u",") + String::Format(u"{0}", i));
            cell->set_BackgroundColor(Color::get_LightGray());
        }
        for (int i = 6; i < 18; i++)
        {
            row->get_Cells()->Add(String(u"cell ") + String::Format(u"{0}", rowCounter) + String(u",") +
                                  String::Format(u"{0}", i));
        }
    }
    document->Save(outputFile);
}
```

### 테이블 셀 내부 텍스트 회전

인접한 네 셀에 각각 0도, 90도, 180도, 270도로 회전된 중앙 정렬 텍스트를 표시합니다.

1. 테두리가 있는 [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/)를 생성하고 최소 높이가 200포인트인 [`Row`](https://reference.aspose.com/pdf/cpp/aspose.pdf/row/)를 하나 추가하세요.
2. 셀 네 개를 추가하고, 각 셀에 [`TextFragment`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)를 중앙 정렬하세요.
3. [`TextFragmentState`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/)의 회전각을 각각 0도, 90도, 180도, 270도로 설정하세요.
4. 테이블을 페이지의 [`Paragraphs`](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) 컬렉션에 추가하고 PDF를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RotatedTextTable(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 0.5f, Color::get_Black()));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 0.5f, Color::get_Black()));
    auto row = table->get_Rows()->Add();
    row->set_MinRowHeight(200);
    for (int cellCount = 0; cellCount < 4; cellCount++)
    {
        auto cell = row->get_Cells()->Add();
        auto textFragment =
            MakeObject<TextFragment>(String(u"Cell 1 ") + String::Format(u"{0}", (cellCount - 1)));
        textFragment->get_TextState()->set_Rotation(90 * cellCount);
        textFragment->set_HorizontalAlignment(HorizontalAlignment::Center);
        cell->get_Paragraphs()->Add(textFragment);
    }
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

## 관련 테이블 주제

- [테이블 작업](/pdf/ko/cpp/working-with-tables/)
- [표 추출](/pdf/ko/cpp/extract-table-from-existing-pdf-document/)
- [데이터 소스와 함께 표 통합](/pdf/ko/cpp/integrate-table/)
- [표 조작](/pdf/ko/cpp/manipulate-tables-in-existing-pdf/)
- [테이블 제거](/pdf/ko/cpp/remove-tables-from-existing-pdf/)
