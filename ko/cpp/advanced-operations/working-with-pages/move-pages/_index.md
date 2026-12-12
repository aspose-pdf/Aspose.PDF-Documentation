---
title: "C++에서 PDF 페이지 이동"
linktitle: "페이지 이동"
type: docs
weight: 80
url: /ko/cpp/move-pages/
description: "Aspose.PDF for C++를 사용하여 페이지를 새 PDF로 이동하거나 페이지를 원래 문서의 끝으로 이동합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 페이지 전송 및 문서 재정렬"
Abstract: "Aspose.PDF for C++를 사용하여 하나 이상의 페이지를 새 PDF로 이동하는 방법을 알아보세요. 또 다른 예제는 두 번째 페이지를 원래 문서의 끝으로 이동합니다."
---

Aspose.PDF for C++를 사용하여 페이지를 새 PDF로 이동하거나 페이지를 원래 문서의 끝으로 이동합니다.

## 페이지를 새 문서로 이동

서로 다른 sourceOutputFile 및 outputFile 경로를 지정합니다. 입력 파일에는 2페이지가 포함되어 있어야 합니다.

1. 입력 PDF을 열고 출력 대상 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하세요.
1. [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)를 호출하여 2페이지를 출력 대상으로 복사하세요.
1. [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/)를 호출하여 원본에서 2페이지를 제거하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 수정된 원본과 출력 대상을 별도의 경로로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void MovePageFromOneDocumentToAnother(System::String inputFile, System::String sourceOutputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto anotherDocument = MakeObject<Document>();

    anotherDocument->get_Pages()->CopyPage(document->get_Pages()->idx_get(2));
    document->get_Pages()->Delete(2);
    document->Save(sourceOutputFile);
    anotherDocument->Save(outputFile);
}
```

## 여러 페이지를 새 문서로 이동합니다

적어도 두 페이지 이상을 포함하고 서로 다른 출력 경로를 갖는 PDF를 사용합니다.

1. 입력 PDF을 열고 출력 대상 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하세요.
1. 소스에서 대상으로 1쪽과 2쪽을 복사합니다. [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)를 사용하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 대상을 저장하세요.
1. 선택된 페이지 배열을 소스의 [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/)에 전달하세요.
1. 수정된 소스를 sourceOutputFile에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <system/array.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void MoveBunchPagesFromOneDocumentToAnother(System::String inputFile, System::String sourceOutputFile, System::String outputFile)
{
    auto srcDocument = MakeObject<Document>(inputFile);
    auto dstDocument = MakeObject<Document>();

    auto pages = MakeArray<int32_t>({1, 2});
    for (int pageIndex : pages) {
        dstDocument->get_Pages()->CopyPage(srcDocument->get_Pages()->idx_get(pageIndex));
    }
    dstDocument->Save(outputFile);
    srcDocument->get_Pages()->Delete(pages);
    srcDocument->Save(sourceOutputFile);
}
```

## 2쪽을 끝으로 이동합니다

이 예제는 2쪽을 끝으로 이동하며, 임의의 대상 위치는 받지 않습니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)를 사용하여 2쪽의 복사본을 추가하세요.
1. [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/)를 사용하여 원본 2쪽을 제거하세요.
1. 결과를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void MovePageInNewLocationInSameDocument(System::String inputFile, System::String outputFile)
{
    auto srcDocument = MakeObject<Document>(inputFile);

    srcDocument->get_Pages()->CopyPage(srcDocument->get_Pages()->idx_get(2));
    srcDocument->get_Pages()->Delete(2);
    srcDocument->Save(outputFile);
}
```
