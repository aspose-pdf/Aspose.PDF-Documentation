---
title: "C++에서 다열 PDF에서 텍스트 추출하기"
linktitle: "다열 PDF에서 텍스트 추출하기"
type: docs
weight: 30
url: /ko/cpp/text-extraction-from-multi-column-pdf/
description: "Aspose.PDF for C++를 사용하여 다열 PDF 레이아웃의 텍스트에 대한 字體 크기 감소 및 추출 배율 설정을 탐색합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 다열 PDF 레이아웃의 텍스트 추출 조정하기"
Abstract: "Aspose.PDF for C++에서PDF 텍스트 추출 시 字體 크기 감소 및 순수(Pure) 포맷팅을 배율 계수와 함께 탐색합니다. 예제는 두 가지 접근 방식 모두를 보여주지만, 추출 순서는 입력 문서마다 검토되어야 합니다."
---

## 字體 크기를 줄인 후 텍스트 추출하기

재로드된 문서에서 텍스트를 추출하기 전에 메모리 내 텍스트 단편 크기를 조정하기.

이 기술은 중간 문서를 변경합니다. 입력에 대한 추출 순서를 검토하시기 바랍니다. 예제는 올바른 열 순서를 보장하지 않습니다.

1. 입력 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/)를 생성하고 모든 페이지를 처리합니다.
1. 각 프래그먼트의 글꼴 크기에 reduceRatio를 곱합니다.
1. 수정된 문서를 메모리 스트림에 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.
1. 스트림에서 문서를 다시 로드하고 [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/)로 처리합니다.
1. 추출한 텍스트를 출력 파일에 기록합니다.

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;


void ExtractTextReduceFont(String inputFile, String outputFile, float reduceRatio)
{
    auto document = MakeObject<Document>(inputFile);
    auto fragmentAbsorber = MakeObject<TextFragmentAbsorber>();
    document->get_Pages()->Accept(fragmentAbsorber);
    for (auto& fragment : fragmentAbsorber->get_TextFragments()) {
        fragment->get_TextState()
            ->set_FontSize((fragment->get_TextState()->get_FontSize() * reduceRatio));
    }

    auto stream = MakeObject<System::IO::MemoryStream>();
    document->Save(stream);
    auto document2 = MakeObject<Document>(stream);
    auto textAbsorber = MakeObject<TextAbsorber>();
    document2->get_Pages()->Accept(textAbsorber);
    System::IO::File::WriteAllText(outputFile, textAbsorber->get_Text());
}
```

## 스케일 팩터를 사용하여 텍스트를 추출합니다

텍스트를 명시적으로 편집하지 않고 순수 텍스트 서식 및 배율 계수를 구성합니다.

1. 입력을 PDF로 열고 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 순수 서식을 적용한 [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/)와 [TextExtractionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/)를 생성하세요.
1. 축소 비율로 ScaleFactor 설정 및 추출 옵션 할당
1. 모든 페이지 처리
1. 추출된 텍스트를 출력 파일에 쓰기

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextExtractionOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;


void ExtractTextScaleFactor(String inputFile, String outputFile, float reduceRatio)
{
    auto document = MakeObject<Document>(inputFile);
    auto textAbsorber = MakeObject<TextAbsorber>();
    auto extractionOptions = MakeObject<TextExtractionOptions>(TextExtractionOptions::TextFormattingMode::Pure);
    extractionOptions->set_ScaleFactor(reduceRatio);
    textAbsorber->set_ExtractionOptions(extractionOptions);
    document->get_Pages()->Accept(textAbsorber);
    System::IO::File::WriteAllText(outputFile, textAbsorber->get_Text());
}
```
