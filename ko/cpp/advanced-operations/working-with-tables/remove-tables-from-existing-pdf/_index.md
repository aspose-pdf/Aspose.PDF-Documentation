---
title: "C++에서 기존 PDF 문서에서 테이블 제거하기"
linktitle: "테이블 제거"
type: docs
weight: 50
url: /ko/cpp/remove-tables-from-existing-pdf/
description: "C++에서 선택한 PDF 페이지에서 검출된 첫 번째 테이블 또는 모든 검출된 테이블 제거하기."
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 TableAbsorber를 사용하여 검출된 PDF 테이블 삭제하기"
Abstract: "선택한 PDF 페이지에서 테이블을 찾고 검출된 테이블 중 하나 또는 모두 제거하기. 두 예제 모두 첫 번째 페이지를 처리합니다."
---

## 페이지에서 첫 번째 테이블 제거하기

페이지 1에서 테이블을 검출한 후, 코드에서 첫 번째 테이블을 제거하고 수정된 PDF를 저장합니다.

1. 입력 PDF를 [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 열고 1쪽을 선택하세요.
2. 해당 쪽의 표를 찾기 위해 [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/)를 호출하세요.
3. 첫 번째로 감지된 표를 사용해 [`TableAbsorber::Remove()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/remove/)를 호출하고 PDF를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <system/collections/list.h>
#include <stdexcept>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveOneTable(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);
    if (absorber->get_TableList()->get_Count() == 0)
        throw std::runtime_error("No tables found");
    absorber->Remove(absorber->get_TableList()->idx_get(0));
    document->Save(outputFile);
}
```

## 감지된 모든 표를 쪽에서 제거합니다

감지된 표를 1쪽에서 지우려면, 각각의 표를 제거한 후 업데이트된 PDF를 저장합니다.

1. 입력 PDF를 [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 열고 1페이지를 선택하세요.
2. [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/)를 호출하여 해당 페이지의 테이블을 찾습니다.
3. 감지된 [`AbsorbedTable`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedtable/) 객체를 제거하기 전에 벡터로 복사하세요.
4. 복사된 각 테이블에 대해 [`TableAbsorber::Remove()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/remove/)를 호출하고 PDF를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <system/collections/list.h>
#include <vector>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveAllTables(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);
    std::vector<SharedPtr<AbsorbedTable>> tables;
    for (auto table : absorber->get_TableList())
        tables.push_back(table);
    for (auto table : tables)
        absorber->Remove(table);
    document->Save(outputFile);
}
```

## 관련 테이블 주제

- [테이블 사용하기](/pdf/ko/cpp/working-with-tables/)
- [테이블 추가](/pdf/ko/cpp/add-table-in-existing-pdf-document/)
- [테이블 추출](/pdf/ko/cpp/extract-table-from-existing-pdf-document/)
- [테이블과 데이터 소스 통합](/pdf/ko/cpp/integrate-table/)
- [테이블 조작](/pdf/ko/cpp/manipulate-tables-in-existing-pdf/)
