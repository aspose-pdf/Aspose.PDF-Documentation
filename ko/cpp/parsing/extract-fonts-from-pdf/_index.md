---
title: "C++에서 PDF 문서의 글꼴 검사하기"
linktitle: "PDF에서 글꼴 추출하기"
type: docs
weight: 30
url: /ko/cpp/extract-fonts-from-pdf/
description: "Aspose.PDF for C++를 사용해 PDF 문서에 사용된 글꼴 이름 나열하기"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 문서에 사용된 글꼴 이름 나열하기"
Abstract: "Aspose.PDF for C++를 사용해 PDF 문서의 글꼴 컬렉션을 가져오는 방법을 배우세요. GetAllFonts()와 FontName을 사용해 포함된 글꼴 파일을 내보내지 않고 글꼴 이름을 나열하세요."
---

Aspose.PDF for C++를 사용해 PDF 문서에 사용된 글꼴 이름 나열하기

## 문서 글꼴 이름 나열하기

문서의 글꼴 컬렉션을 검사하고 각 글꼴 이름을 출력합니다.

이 예제는 글꼴 이름을 나열하지만 포함된 글꼴 파일을 저장하지 않습니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)에서 입력 PDF를 엽니다.
1. 문서 글꼴 유틸리티에서 GetAllFonts()를 호출하세요.
1. [Font](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/font/) 개체를 반복하면서 FontName을 읽으세요.
1. 각 글꼴 이름을 인쇄합니다.

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>

using namespace System;
using namespace Aspose::Pdf;
void ExtractFonts(System::String inputFile)
{

    // Open PDF document
    auto document = MakeObject<Document>(inputFile);
    auto fonts = document->get_FontUtilities()->GetAllFonts();
    for (auto& font : fonts)
    {
        Console::WriteLine(System::String(u"Font Name: {0}"), font->get_FontName());
    }
}
```
