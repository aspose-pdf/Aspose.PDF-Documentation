---
title: "PDF 문서를 프로그래밍 방식으로 생성하기"
linktitle: "PDF 생성하기"
type: docs
weight: 10
url: /ko/cpp/create-document/
description: "C++에서 PDF 문서를 생성하고 페이지를 추가한 후 텍스트를 입력하고 Aspose.PDF를 사용하여 저장하기."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 텍스트가 포함된 PDF 페이지 생성하기"
Abstract: "Aspose.PDF for C++를 사용하여 PDF 문서를 생성하고 페이지를 추가하며 TextFragment를 삽입하는 방법을 알아보세요. 이 예제는 \"Hello World!\" 텍스트가 포함된 단일 페이지 문서를 저장합니다."
---

보고서, 청구 송장 및 기타 생성 문서용으로 프로그래밍 방식으로 PDF 파일을 생성하기.

## 텍스트가 포함된 PDF 생성하기

1. 빈 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하세요.
1. [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/)를 사용하여 문서에 페이지를 추가하세요.
1. Hello World!를 포함하는 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)를 생성하세요.
1. 텍스트 조각을 페이지의 [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) 컬렉션에 추가하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreatePDF(String path_outfile) {
    // Initialize document object
    auto document = MakeObject<Document>();
    // Add page
    auto page = document->get_Pages()->Add();

    // Add text to new page
    auto textFragment = MakeObject<TextFragment>(u"Hello World!");
    page->get_Paragraphs()->Add(textFragment);

    // Save updated PDF
    document->Save(path_outfile);
}
```
