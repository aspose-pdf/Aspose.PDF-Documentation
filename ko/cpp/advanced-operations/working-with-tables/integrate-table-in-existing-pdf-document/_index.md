---
title: "C++에서 CSV에서 PDF 테이블 생성"
linktitle: "데이터 소스와 테이블 통합"
type: docs
weight: 30
url: /ko/cpp/integrate-table/
description: "C++에서 선택한 CSV 열을 읽어 PDF에 테이블 쓰기"
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 CSV 데이터를 PDF 테이블로 가져오기"
Abstract: "쉼표로 구분된 레코드를 읽어 헤더를 선택한 테이블 열에 매핑합니다. 헤더와 최대 20개의 데이터 행을 새로운 PDF에 기록합니다."
---

## CSV 데이터에서 PDF 테이블 생성

CSV 가져오기 기능은 네 개의 필드(도시, 국가, 인구, ISO3)를 표시된 헤더와 최대 20개의 데이터 행을 가진 PDF 테이블에 매핑합니다.

1. CSV 줄을 행으로 읽고 네 개의 필수 헤더 이름을 찾습니다.
2. [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/)를 생성하며, 각 셀에 외곽선과 아래쪽 테두리를 설정하세요.
3. 선택한 열 순서에 따라 헤더와 최대 20개의 데이터 행을 복사합니다. 누락된 값은 빈 문자열로 사용하고, 헤더 셀은 색상을 칠합니다.
4. 테이블을 새로운 [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)의 페이지에 추가하고 PDF를 저장하세요.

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
#include <system/io/file.h>
#include <system/array.h>
#include <vector>
#include <algorithm>
#include <stdexcept>
#include <initializer_list>

using namespace System;
using namespace Aspose::Pdf;

void CreatePdfFromCsv(String inputFile, String outputFile)
{
    std::vector<std::vector<String>> rows;
    for (const auto &line : System::IO::File::ReadAllLines(inputFile))
    {
        std::vector<String> row;
        String value;
        bool quoted = false;
        for (int i = 0; i < line.get_Length(); ++i)
        {
            auto ch = line[i];
            if (ch == u'"')
            {
                if (quoted && i + 1 < line.get_Length() && line[i + 1] == u'"')
                {
                    value += u'"';
                    ++i;
                }
                else
                    quoted = !quoted;
            }
            else if (ch == u',' && !quoted)
            {
                row.push_back(value);
                value = String::Empty;
            }
            else
                value += ch;
        }
        row.push_back(value);
        rows.push_back(row);
    }
    if (rows.empty())
        throw std::runtime_error("CSV file is empty");
    std::vector<size_t> columns;
    for (const auto &name : {u"city", u"country", u"population", u"iso3"})
    {
        auto it = std::find(rows[0].begin(), rows[0].end(), String(name));
        if (it == rows[0].end())
            throw std::runtime_error("Required CSV column is missing");
        columns.push_back(it - rows[0].begin());
    }
    auto document = MakeObject<Document>();
    auto table = MakeObject<Table>();
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1.0f, Color::get_LightGray()));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::Bottom, 1.0f, Color::get_LightGray()));
    for (size_t i = 0; i < std::min<size_t>(21, rows.size()); ++i)
    {
        auto row = table->get_Rows()->Add();
        if (i == 0)
            row->set_IsRowBroken(false);
        for (auto column : columns)
        {
            auto cell = row->get_Cells()->Add(column < rows[i].size() ? rows[i][column] : String::Empty);
            if (i == 0)
                cell->set_BackgroundColor(Color::get_LightGray());
        }
    }
    document->get_Pages()->Add()->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

## 관련 테이블 주제

- [테이블 사용하기](/pdf/ko/cpp/working-with-tables/)
- [테이블 추가하기](/pdf/ko/cpp/add-table-in-existing-pdf-document/)
- [테이블 추출하기](/pdf/ko/cpp/extract-table-from-existing-pdf-document/)
- [테이블 조작하기](/pdf/ko/cpp/manipulate-tables-in-existing-pdf/)
- [테이블 제거](/pdf/ko/cpp/remove-tables-from-existing-pdf/)
