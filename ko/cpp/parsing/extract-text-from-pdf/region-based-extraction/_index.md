---
title: "C++에서 영역 기반 텍스트 추출"
linktitle: "영역 기반 추출"
type: docs
weight: 20
url: /ko/cpp/region-based-extraction/
description: "Aspose.PDF for C++를 사용하여 페이지 사각형에서 텍스트를 추출하고 제공된 문단 기하학적 구조 예제를 검토합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 페이지 사각형 내의 PDF 텍스트 추출"
Abstract: "Aspose.PDF for C++를 사용하여 선택한 페이지에서 사각형 영역으로 PDF 텍스트 추출을 제한하는 방법을 배웁니다. TextSearchOptions와 LimitToPageBounds를 구성한 후, TextAbsorber를 사용하여 해당 영역의 텍스트를 파일에 기록합니다."
---

## 사각형에서 텍스트 추출

선택한 페이지의 제공된 영역으로 추출을 제한합니다.

유효한 페이지 번호와 페이지 좌표 시스템 내의 사각형을 제공하세요.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 열어세요.
1. 제공된 [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/)를 사용하여 [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/) 및 [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/)를 생성하세요.
1. LimitToPageBounds를 활성화하고 검색 옵션을 지정하세요.
1. pageNumber를 선택하고 흡수체를 사용하여 Accept()를 호출하세요.
1. 추출된 텍스트를 출력 파일에 기록하세요.

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;


void ExtractTextFromRegion(
    System::String inputFile,
    System::String outputFile,
    int pageNumber,
    System::SharedPtr<Rectangle> rectangle)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextAbsorber>();
    auto options = MakeObject<TextSearchOptions>(rectangle);
    options->set_LimitToPageBounds(true);
    absorber->set_TextSearchOptions(options);
    document->get_Pages()->idx_get(pageNumber)->Accept(absorber);
    System::IO::File::WriteAllText(outputFile, absorber->get_Text());
}
```
