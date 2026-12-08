---
title: "PDF 페이지를 C++로 추가"
linktitle: "페이지 추가"
type: docs
weight: 10
url: /ko/cpp/add-pages/
description: "Aspose.PDF for C++를 사용하여 빈 페이지 추가, 특정 위치에 페이지 삽입, 또는 다른 PDF에서 페이지 복사"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++로 PDF에 페이지 추가, 삽입 및 복사"
Abstract: "Aspose.PDF for C++를 사용하여 빈 PDF 페이지를 끝에 추가하거나 지정된 위치에 삽입하는 방법을 배웁니다. 별도의 예제는 다른 PDF 문서에서 페이지를 복사합니다."
---

Aspose.PDF for C++를 사용하여 빈 페이지 추가, 특정 위치에 페이지 삽입, 또는 다른 PDF에서 페이지 복사

## 끝에 빈 페이지 추가

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 문서 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)에 대해 [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/)를 호출하세요.
1. 결과를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.


```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddEmptyPageToEnd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Add();
    document->Save(outputFile);
}
```

## 빈 페이지를 삽입합니다

최소 한 페이지 이상을 갖는 입력 PDF를 사용합니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)의 2번째 위치에서 [Insert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/insert/)를 호출하세요.
1. 결과를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void InsertEmptyPage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Insert(2);
    document->Save(outputFile);
}
```

## 다른 문서에서 페이지 복사하기

출력 결과는 복사된 페이지 앞에 새로운 텍스트 페이지가 포함됩니다.

1. 출력 결과 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 입력 파일 PDF를 여세요.
1. [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)를 사용하여 첫 페이지를 추가하세요.
1. [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)를 호출하여 입력된 PDF의 1페이지를 추가하세요.
1. 결과를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddPageFromAnotherDocument(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto anotherDocument = MakeObject<Document>(inputFile);

    document->get_Pages()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(u"This is first page!"));
    document->get_Pages()->CopyPage(anotherDocument->get_Pages()->idx_get(1));
    document->Save(outputFile);
}
```
