---
title: "PDF 페이지를 C++로 추출"
linktitle: "페이지 추출"
type: docs
weight: 60
url: /ko/cpp/extract-pages/
description: "Aspose.PDF for C++를 사용하여 선택한 PDF 페이지를 입력 파일을 유지한 채 새 문서로 복사합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "선택한 PDF 페이지를 C++로 별도 문서로 추출"
Abstract: "Aspose.PDF for C++를 사용하여 하나 또는 여러 개의 PDF 페이지를 새 문서로 추출하는 방법을 알아보세요. 예제에서는 선택한 페이지를 입력 파일을 유지한 채 복사합니다."
---

Aspose.PDF for C++를 사용하여 선택한 PDF 페이지를 입력 파일을 유지한 채 새 문서로 복사합니다.

## 단일 페이지 추출

입력 PDF에는 2쪽이 포함되어야 합니다. 원본 문서는 수정되지 않습니다.

1. 입력 PDF를 열고 출력물 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하세요.
1. [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)를 호출하여 2쪽을 출력 문서로 복사하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 출력물을 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractPage(System::String inputFile, System::String outputFile)
{
    auto srcDocument = MakeObject<Document>(inputFile);
    auto dstDocument = MakeObject<Document>();

    dstDocument->get_Pages()->CopyPage(srcDocument->get_Pages()->idx_get(2));
    dstDocument->Save(outputFile);
}
```

## 여러 페이지 추출

입력 PDF에는 최소 3쪽 이상이 포함되어야 합니다.

1. 입력 PDF를 열고 출력물 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하세요.
1. 2쪽과 3쪽의 페이지 번호를 포함하는 배열을 생성하세요.
1. 지정된 순서로 제공된 각 선택된 페이지에 대해 [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)를 호출하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 출력을 저장하세요.

```cpp
#include <system/array.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractBunchPages(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto anotherDocument = MakeObject<Document>();

    auto pages = MakeArray<int32_t>({2, 3});
    for (int pageIndex : pages) {
        anotherDocument->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageIndex));
    }
    anotherDocument->Save(outputFile);
}
```
