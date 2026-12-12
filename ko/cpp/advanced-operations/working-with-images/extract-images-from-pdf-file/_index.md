---
title: "C++에서 PDF에서 이미지 추출하기"
linktitle: "이미지 추출"
type: docs
weight: 30
url: /ko/cpp/extract-images-from-pdf-file/
description: "임베딩된 PDF 이미지 저장하기, 특정 영역에 위치한 이미지의 배치만 추출하고 Aspose.PDF for C++를 사용하여 이미지 대체 텍스트 읽기"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 이미지 내보내기 및 대체 텍스트 읽기"
Abstract: "Aspose.PDF for C++를 사용하여 임베딩된 PDF 이미지를 저장하고 페이지 영역별로 이미지 배치를 필터링하는 방법 알아보기. 별도 예제로는 대체 텍스트를 읽어 각 감지된 배치마다 반환된 첫 번째 항목을 인쇄하는 방법을 설명합니다."
---

임베딩된 PDF 이미지 저장하기, 특정 영역에 위치한 이미지의 배치만 추출하고 Aspose.PDF for C++를 사용하여 이미지 대체 텍스트 읽기

## 첫 번째 이미지 저장하기

입력 파일의 1페이지에 적어도 하나의 이미지 리소스가 포함되어야 합니다. 이 기능은 렌더링된 페이지가 아니라 내장 이미지를 내보냅니다.

1. 입력 파일 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 출력 파일 스트림을 생성하세요.
1. 1페이지에서 첫 번째 [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) 리소스를 선택하세요.
1. 이미지에 대해 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/)를 호출하고, 출력 스트림을 전달하세요.
1. 스트림을 닫으세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto output = System::IO::File::Create(outputFile);
    document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->idx_get(1)->Save(output);
    output->Close();
}
```

## 영역 내부에 배치된 이미지를 추출합니다

예를 들어, image_index.jpg는 image_1.jpg, image_2.jpg 등으로 변환됩니다. 이 함수는 해당 영역의 사각형 영역을 기준으로 배치를 필터링한 후 완전한 내장 이미지를 내보내며, 영역에 따라 이미지 픽셀을 자르지는 않습니다.

1. 리터럴 텍스트 ‘index’를 포함하는 출력 파일 이름을 지정해야 합니다.
1. 입력 파일 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/)로 1페이지를 방문하세요.
1. (0, 0)에서 (590, 590)까지의 영역에서 [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) 영역을 생성하세요.
1. 왼쪽 하단 및 오른쪽 상단 배치 코너가 모두 영역 내에 포함되어 있는지 확인하세요.
1. 일치하는 각 [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/)에 대해 해당 [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/)를 번호가 매겨진 출력 스트림에 저장합니다.
1. 각 출력 스트림을 닫으세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFromRegion(String inputFile, String outputFile)
{
    if (outputFile.Contains(u"index") == false)
    {
        std::cout << "Please provide a valid output filename containing 'index'." << std::endl;
        return;
    }
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    auto region = MakeObject<Rectangle>(0, 0, 590, 590);
    int index = 1;
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto rect = placement->get_Rectangle();
        auto lower = MakeObject<Point>(rect->get_LLX(), rect->get_LLY());
        auto upper = MakeObject<Point>(rect->get_URX(), rect->get_URY());
        if (!region->Contains(lower, true) || !region->Contains(upper, true))
            continue;
        auto output = System::IO::File::Create(outputFile.Replace(u"index", String::Format(u"{0}", index++)));
        placement->get_Image()->Save(output);
        output->Close();
    }
}
```

## 이미지 대체 텍스트를 읽습니다

outputFile 매개변수는 사용되지 않습니다: 이 함수는 콘솔에 쓰기만 수행하며, 각 배치에 대해 반환된 대체 텍스트 항목 중 처음 하나만 인쇄합니다. GetAlternativeText()를 노출하는 SDK 버전을 사용하세요.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 페이지 1을 방문합니다 ([ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/) 사용).
1. 감지된 [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/) 객체들을 순회하세요.
1. 각 [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/)에 대해 페이지를 인자로 하여 [GetAlternativeText()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/)를 호출하세요.
1. 반환된 첫 번째 항목을 출력하며, 아무것도 반환되지 않으면 빈 문자열을 출력하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;


void ExtractAltText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto lines = placement->get_Image()->GetAlternativeText(page);
        std::cout << "Alt Text: " << (lines->get_Count() ? lines->idx_get(0) : String::Empty) << std::endl;
    }
}
```
