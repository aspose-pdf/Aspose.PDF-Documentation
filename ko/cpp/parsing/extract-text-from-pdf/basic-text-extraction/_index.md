---
title: "C++에서 기본 텍스트 추출"
linktitle: "기본 텍스트 추출"
type: docs
weight: 10
url: /ko/cpp/basic-text-extraction/
description: "Aspose.PDF for C++를 사용하여 모든 페이지, 첫 번째 페이지 또는 감지된 문단에서 텍스트 추출하기"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 문서, 페이지 및 문단 텍스트 추출하기"
Abstract: "Aspose.PDF for C++에서 TextAbsorber를 사용하여 모든 PDF 페이지 또는 선택한 페이지에서 텍스트를 추출하는 방법 배우기. ParagraphAbsorber를 사용하여 감지된 문단을 검사하고 텍스트를 수집하기."
---

Aspose.PDF for C++를 사용하여 모든 페이지, 첫 번째 페이지 또는 감지된 문단에서 텍스트 추출하기

## 모든 페이지에서 텍스트 추출하기

문서 텍스트를 하나의 출력 파일로 수집합니다.

1. 입력 파일 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/)를 생성하세요.
1. 흡수기(absorber)를 페이지 컬렉션의 Accept() 메서드에 전달하세요.
1. 흡수기의 Text 속성을 읽으세요.
1. 추출한 텍스트를 출력 파일에 쓰세요.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ExtractTextFromAllThePages(System::String path_infile, System::String path_outfile) {


    // Open document
    auto document = MakeObject<Document>(path_infile);

    // Create TextAbsorber object to extract text
    auto textAbsorber = MakeObject<TextAbsorber>();
    // Accept the absorber for all the pages
    document->get_Pages()->Accept(textAbsorber);
    // Get the extracted text
    auto extractedText = textAbsorber->get_Text();

    System::IO::File::WriteAllText(path_outfile, extractedText);
}
```
