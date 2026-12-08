---
title: "C++에서 PDF 문서에서 페이지 삭제"
linktitle: "페이지 삭제"
type: docs
weight: 50
url: /ko/cpp/delete-pages/
description: "Aspose.PDF for C++를 사용하여 PDF 문서에서 단일 페이지 또는 선택한 페이지 집합을 제거합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF에서 단일 페이지 또는 다중 페이지 제거"
Abstract: "Aspose.PDF for C++를 사용하여 PDF 문서에서 단일 페이지 또는 선택한 페이지 집합을 삭제하는 방법을 알아보세요. 지정된 페이지를 제거한 후 수정된 문서를 저장합니다."
---

Aspose.PDF for C++를 사용하여 PDF 문서에서 단일 페이지 또는 선택한 페이지 집합을 제거합니다.

## 단일 페이지 삭제

입력 PDF는 2페이지를 포함해야 합니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 2페이지에 대해 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)에서 [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/)를 호출하세요.
1. 결과를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void DeletePage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Delete(2);
    document->Save(outputFile);
}
```

## 여러 페이지 삭제

입력 PDF는 최소 네 페이지를 포함해야 합니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 2, 3, 4페이지 번호를 포함하는 배열을 생성하세요.
1. [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)에서 [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/)(으)로 배열을 전달하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 결과를 저장하세요.

```cpp
#include <system/array.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void DeleteBunchPages(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Delete(MakeArray<int32_t>({2, 3, 4}));
    document->Save(outputFile);
}
```
