---
title: "PDF 페이지 스탬프를 C++로 추가"
linktitle: "페이지 스탬프"
type: docs
weight: 130
url: /ko/cpp/page-stamps-in-the-pdf-file/
description: "Aspose.PDF for C++를 사용하여 다른 PDF의 첫 페이지를 대상 PDF의 첫 페이지 배경 스탬프로 사용"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++로 소스 PDF 페이지를 배경으로 오버레이"
Abstract: "Aspose.PDF for C++의 PdfPageStamp를 사용해 다른 PDF의 첫 페이지를 대상 문서의 첫 페이지에 겹치는 방법을 설명합니다. 스탬프는 배경 모드로 작동하며 새 페이지를 삽입하지 않고 기존 페이지에 콘텐츠를 추가합니다."
---

Aspose.PDF for C++를 사용하여 다른 PDF의 첫 페이지를 대상 PDF의 첫 페이지 배경 스탬프로 사용

## 다른 PDF의 페이지에 스탬프 찍기

두 PDF 모두 적어도 한 페이지 이상 포함해야 합니다. 이 기능은 대상 문서에 새 페이지를 추가하는 것이 아니라 기존 페이지 콘텐츠 위에 겹쳐 씁니다.

1. 입력 파일 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. pageStampFile과 소스 페이지 번호 1에서 [PdfPageStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfpagestamp/)를 생성하세요.
1. 백그라운드 모드를 활성화합니다.
1. 대상 문서의 1페이지에 [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/)를 호출하세요.
1. 결과를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/PdfPageStamp.h>

using namespace System;
using namespace Aspose::Pdf;

void AddPageStamp(System::String inputFile, System::String pageStampFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto pageStamp = MakeObject<PdfPageStamp>(pageStampFile, 1);
    pageStamp->set_Background(true);
    document->get_Pages()->idx_get(1)->AddStamp(pageStamp);
    document->Save(outputFile);
}
```
