---
title: "C++로 Hello World PDF 생성하기"
linktitle: "Hello World 예제"
type: docs
weight: 20
url: /ko/cpp/hello-world-example/
description: "C++에서 Aspose.PDF를 사용해 PDF를 생성하는 방법을 알아보세요. 정해진 좌표에 스타일이 적용된 \"Hello, world!\" 텍스트를 추가하고 문서를 저장합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "단계별 C++ PDF 텍스트 예제"
Abstract: "PDF 페이지를 생성하고, 명시된 좌표에 스타일이 적용된 TextFragment를 Aspose.PDF for C++를 사용해 추가합니다. 이 예제는 문서를 저장하기 전에 타임스 뉴 롼만(Times New Roman), 12포트 크기, 노란색 텍스트 및 파란색 배경을 적용합니다."
---

이 튜토리얼에서는 Aspose.PDF for C++를 사용해 C++에서 PDF 문서를 만드는 방법을 설명합니다. 예제는 페이지를 만들고 좌표 (100, 600)에 "Hello, world!" 텍스트를 추가한 다음, 12포인트 Times New Roman 글꼴을 적용하고 결과를 PDF 파일로 저장합니다.

이 예제를 사용하여 데스크톱, 콘솔 및 서버 애플리케이션에서 PDF를 생성하는 데 활용할 수 있습니다. 또한 텍스트를 배치하고 글꼴 및 배경 속성을 변경하는 기본 워크플로우도 보여줍니다.

## 사전 요구 사항

- C++ 프로젝트에서 Aspose.PDF for C++ SDK 헤더와 라이브러리를 설정하세요.
- 애플리케이션이 실행되는 환경에서 Times New Roman 글꼴을 사용할 수 있도록 준비하세요.
- 출력 PDF를 저장할 수 있는 경로를 준비하세요.

프로젝트 설정 관련 설명은 [Aspose.PDF for C++ 설치](/pdf/ko/cpp/installation/)를 참조하세요.

## PDF 문서 만들기

`SimpleExample` 함수는 다음 단계를 수행합니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하세요.
1. [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/)를 사용하여 새 페이지를 추가하세요.
1. "Hello, world!"라는 텍스트를 포함하는 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)를 생성하세요.
1. [Position](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/position/)를 사용하여 프래그먼트의 위치를 (100, 600)으로 설정하세요.
1. [TextFragmentState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/)에서 글꼴 크기를 12포인트로 설정하고 [FontRepository::FindFont()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/findfont/)로 Times New Roman 글꼴을 찾으세요.
1. [Color](https://reference.aspose.com/pdf/cpp/aspose.pdf/color/)를 사용하여 배경을 파란색, 전경을 노란색으로 설정하세요.
1. [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/)를 페이지용으로 생성하고 [AppendText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/appendtext/)를 사용하여 텍스트를 추가하세요.
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 호출하여 문서를 `outputFile`에 저장하세요.

## C++ 코드 예시

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void SimpleExample(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto text = MakeObject<TextFragment>(u"Hello, world!");
    text->set_Position(MakeObject<Position>(100, 600));
    text->get_TextState()->set_FontSize(12);
    text->get_TextState()->set_Font(FontRepository::FindFont(u"Times New Roman"));
    text->get_TextState()->set_BackgroundColor(Color::get_Blue());
    text->get_TextState()->set_ForegroundColor(Color::get_Yellow());
    MakeObject<TextBuilder>(page)->AppendText(text);
    document->Save(outputFile);
}
```

## 실행 및 검증

`SimpleExample(outputFile)`에 쓰기 가능한 출력 경로를 전달하고, 애플리케이션을 실행한 후 생성된 PDF를 엽니다. 요청한 위치에 "Hello, world!"가 표시되며, 텍스트 및 배경색이 설정된 값과 일치하는지 확인합니다.

## 다음 단계

- 여러 콘텐츠 유형을 하나의 문서에 결합하여 [이미지, 텍스트 및 표가 포함된 PDF 생성](/pdf/ko/cpp/complex-pdf-example/) 수행
- 추가 문서 생성 옵션을 탐색하기 위해 [C++에서 PDF 문서 생성](/pdf/ko/cpp/working-with-documents/) 수행
