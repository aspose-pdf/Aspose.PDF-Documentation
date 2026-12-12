---
title: "C++에서 기존 PDF 문서의 테이블 업데이트"
linktitle: "테이블 조작"
type: docs
weight: 40
url: /ko/cpp/manipulate-tables-in-existing-pdf/
description: "C++에서 PDF의 첫 번째 페이지에서 감지된 테이블의 셀 텍스트 변경 또는 감지된 테이블 교체"
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 테이블 텍스트 편집 및 테이블 교체"
Abstract: "TableAbsorber을(를) 사용하여 PDF 페이지에서 테이블 식별. 감지된 셀 조각을 업데이트하거나 감지된 테이블을 새로 빌드한 테이블로 교체."
---

## 테이블 셀 내 텍스트 교체

단일 셀을 업데이트하기 위해 코드는 1페이지에서 감지된 첫 번째 테이블의 왼쪽 상단 셀의 두 번째 텍스트 조각을 변경하고 PDF을(를) 저장합니다.

1. 입력 PDF을(를) [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 열고 1쪽을 선택하세요.
2. 해당 페이지의 표를 찾으려면 [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/)을(를) 호출하세요.
3. 첫 번째 표, 해당 표의 첫 번째 행, 그리고 첫 번째 [`AbsorbedCell`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedcell/)을(를) 선택하세요.
4. 두 번째 [`TextFragment`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)의 텍스트를 `New Value`로 설정합니다. 이 샘플에서는 해당 셀에 최소 두 개의 텍스트 조각이 필요합니다.
5. [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)을(를) 출력 PDF에 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedCell.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedRow.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <system/collections/list.h>
#include <stdexcept>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceCells(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);
    if (absorber->get_TableList()->get_Count() == 0)
        throw std::runtime_error("No tables found");
    auto rows = absorber->get_TableList()->idx_get(0)->get_RowList();
    if (rows->get_Count() == 0)
        throw std::runtime_error("The target table has no rows");
    auto cells = rows->idx_get(0)->get_CellList();
    if (cells->get_Count() == 0)
        throw std::runtime_error("The target row has no cells");
    auto fragments = cells->idx_get(0)->get_TextFragments();
    if (fragments->get_Count() == 0)
        throw std::runtime_error("The target cell has no text fragments");
    fragments->idx_get(1)->set_Text(u"New Value");
    document->Save(outputFile);
}
```

## 기존 테이블 바꾸기

첫 번째 페이지에서 감지된 첫 번째 테이블이 새로운 두 행, 세 열 테이블로 대체됩니다.

1. 입력 파일 PDF을(를) [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 열고 1페이지를 선택하세요.
2. 해당 페이지의 테이블을 찾기 위해 [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/)를 호출하세요.
3. 두 행, 세 열 및 기본 셀 테두리를 가진 새로운 [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/)를 생성하세요.
4. [`TableAbsorber::Replace()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/replace/)를 호출하여 감지된 첫 번째 표를 교체한 후 PDF을 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <system/collections/list.h>
#include <stdexcept>
#include <initializer_list>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTable(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);
    if (absorber->get_TableList()->get_Count() == 0)
        throw std::runtime_error("No tables found");
    auto table = MakeObject<Table>();
    table->set_ColumnWidths(u"100 100 100");
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 1.0f));
    auto row = table->get_Rows()->Add();
    for (const auto &text : {u"Col 1", u"Col 2", u"Col 3"})
        row->get_Cells()->Add(text);
    row = table->get_Rows()->Add();
    for (const auto &text : {u"Col 12", u"Col 22", u"Col 32"})
        row->get_Cells()->Add(text);
    absorber->Replace(page, absorber->get_TableList()->idx_get(0), table);
    document->Save(outputFile);
}
```

## 관련 표 주제

- [표 작업](/pdf/ko/cpp/working-with-tables/)
- [표 추가](/pdf/ko/cpp/add-table-in-existing-pdf-document/)
- [표 추출](/pdf/ko/cpp/extract-table-from-existing-pdf-document/)
- [표를 데이터 소스와 통합](/pdf/ko/cpp/integrate-table/)
- [표 제거](/pdf/ko/cpp/remove-tables-from-existing-pdf/)
