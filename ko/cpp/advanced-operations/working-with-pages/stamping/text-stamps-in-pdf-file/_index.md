---
title: "C++에서 PDF에 텍스트 스탬프 추가"
linktitle: "텍스트 스탬프"
type: docs
weight: 110
url: /ko/cpp/text-stamps-in-the-pdf-file/
description: "PDF 페이지에 텍스트 스탬프를 추가하고 Aspose.PDF for C++를 사용하여 글꼴, 색상, 위치 및 회전을 구성합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 텍스트 스탬프의 위치, 회전 및 스타일 지정"
Abstract: "Aspose.PDF for C++를 사용하여 PDF 페이지에 TextStamp를 추가하는 방법을 알아보세요. 저장하기 전에 스탬프의 글꼴, 색상, 위치, 배경 모드 및 회전을 구성합니다."
---

PDF 페이지에 텍스트 스탬프를 추가하고 Aspose.PDF for C++를 사용하여 글꼴, 색상, 위치 및 회전을 구성합니다.

## 스타일이 지정된 텍스트 스탬프 추가

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 샘플 스탬프가 포함된 [TextStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/textstamp/)를 생성하세요.
1. 배경 모드, 위치 및 90도 회전을 설정하세요.
1. [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/)를 사용하여 Arial을 선택하고 스탬프 텍스트 상태를 구성하세요.
1. 1페이지에서 [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/)를 호출하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 결과를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rotation.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <Aspose.PDF.Cpp/TextStamp.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTextStamp(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto textStamp = MakeObject<TextStamp>(u"Sample Stamp");
    textStamp->set_Background(true);
    textStamp->set_XIndent(100);
    textStamp->set_YIndent(100);
    textStamp->set_Rotate(Rotation::on90);
    textStamp->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
    textStamp->get_TextState()->set_FontSize(14.0f);
    textStamp->get_TextState()->set_FontStyle(FontStyles::Bold | FontStyles::Italic);
    textStamp->get_TextState()->set_ForegroundColor(Color::get_DarkGreen());
    document->get_Pages()->idx_get(1)->AddStamp(textStamp);
    document->Save(outputFile);
}
```
