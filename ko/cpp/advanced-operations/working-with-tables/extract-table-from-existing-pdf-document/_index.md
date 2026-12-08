---
title: "C++에서 PDF에서 표 추출"
linktitle: "표 추출"
type: docs
weight: 20
url: /ko/cpp/extract-table-from-existing-pdf-document/
description: "C++에서 기존 PDF에서 표 행, 셀 및 텍스트 세그먼트 읽기"
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 TableAbsorber를 사용하여 PDF 표 콘텐츠 읽기"
Abstract: "TableAbsorber를 사용하여 PDF의 각 페이지를 스캔하여 표를 찾고, 감지된 각 셀의 텍스트 세그먼트를 읽어 콘솔에 행 단위로 출력하기"
---

## 모든 페이지에서 표 추출

기존 PDF의 모든 페이지를 스캔하면 감지된 표의 텍스트가 추출되며, 코드는 각 행을 줄 단위로 콘솔에 출력합니다.

1. 입력 PDF를 [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 열고 해당 페이지를 반복 처리합니다.
2. 각 페이지마다 새 [`TableAbsorber`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/)를 생성한 후 [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/)를 호출하세요.
3. [`AbsorbedTable`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedtable/) 행 및 [`AbsorbedCell`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedcell/) 객체를 순회하면서 각 셀의 텍스트 세그먼트를 출력하고, 각 행의 끝에 줄 바꿈을 추가합니다.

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
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/TextSegmentCollection.h>
#include <system/collections/list.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void Extract(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto page : document->get_Pages())
    {
        auto absorber = MakeObject<TableAbsorber>();
        absorber->Visit(page);
        for (auto table : absorber->get_TableList())
        {
            std::cout << "Table ----" << std::endl;
            for (auto row : table->get_RowList())
            {
                for (auto cell : row->get_CellList())
                {
                    std::cout << " | ";
                    for (auto fragment : cell->get_TextFragments())
                        for (auto segment : fragment->get_Segments())
                            std::cout << segment->get_Text();
                }
                std::cout << std::endl;
            }
        }
    }
}
```

## 관련 테이블 주제

- [테이블 사용](/pdf/ko/cpp/working-with-tables/)
- [테이블 추가](/pdf/ko/cpp/add-table-in-existing-pdf-document/)
- [데이터 소스와 테이블 통합](/pdf/ko/cpp/integrate-table/)
- [테이블 조작](/pdf/ko/cpp/manipulate-tables-in-existing-pdf/)
- [테이블 제거](/pdf/ko/cpp/remove-tables-from-existing-pdf/)
