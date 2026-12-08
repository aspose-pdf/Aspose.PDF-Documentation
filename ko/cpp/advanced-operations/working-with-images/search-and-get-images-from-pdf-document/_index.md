---
title: "C++에서 PDF의 이미지 검사하기"
linktitle: "이미지 가져오기 및 검색"
type: docs
weight: 50
url: /ko/cpp/search-and-get-images-from-pdf-document/
description: "Aspose.PDF for C++를 사용하여 첫 번째 PDF 페이지에서 이미지 배치 치수, 좌표, 해상도, 색상 유형 및 그리기 변환을 검사합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 이미지 기하학적 구조, 해상도 및 색상 유형 읽기"
Abstract: "Aspose.PDF for C++를 사용하여 이미지 배치 좌표, 치수, 해상도 및 색상 유형을 검사하는 방법을 학습합니다. 예제는 또한 그리기 행렬을 추적하여 첫 번째 페이지에 표시되는 이미지 크기와 유효 해상도를 계산합니다."
---

Aspose.PDF for C++를 사용하여 첫 번째 PDF 페이지에서 이미지 배치 치수, 좌표, 해상도, 색상 유형 및 그리기 변환을 검사합니다.

## 이미지 배치 매개변수 읽기

배치 치수 및 좌표는 소스 이미지 픽셀이 아니라 PDF 포인트 단위로 표시됩니다. outputFile 매개변수는 사용되지 않으며, 결과는 콘솔에 기록됩니다.

1. 입력 파일 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/)를 사용하여 1페이지를 봅니다.
1. 각 [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/)를 반복합니다.
1. 배치 [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/)의 너비, 높이 및 좌하단 좌표를 읽으세요.
1. 수평 및 수직 해상도를 읽어 결과를 인쇄합니다.

```cpp
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DOM/Matrix.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractParams(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto rect = placement->get_Rectangle();
        std::cout << "image width: " << rect->get_Width() << "\nimage height: " << rect->get_Height()
                  << "\nimage LLX: " << rect->get_LLX() << "\nimage LLY: " << rect->get_LLY()
                  << "\nimage horizontal resolution: " << placement->get_Resolution()->get_X()
                  << "\nimage vertical resolution: " << placement->get_Resolution()->get_Y() << std::endl;
    }
}
```

## 이미지 배치 색상 유형 수 계산

이 작업은 감지된 배치 수를 계산하므로 하나의 이미지 리소스가 여러 번 카운트될 수 있습니다. 흑백(BlackAndWhite) 및 정의되지 않음(Undefined) 결과는 총계에는 포함되지만 각 카테고리 카운터에는 포함되지 않습니다. outputFile 매개변수는 사용되지 않습니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/)를 사용하여 1쪽을 방문하세요.
1. 각 배치 [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/)에서 [GetColorType()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/)를 읽으세요.
1. 카운트 [ColorType](https://reference.aspose.com/pdf/cpp/aspose.pdf/colortype/) 값 그레이스케일 및 RGB.
1. 총 배치 수 및 두 분류 카운트를 출력하세요.

```cpp
#include <Aspose.PDF.Cpp/ColorType.h>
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

void ExtractTypes(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    int gray = 0, rgb = 0;
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto type = placement->get_Image()->GetColorType();
        if (type == ColorType::Grayscale)
            ++gray;
        if (type == ColorType::Rgb)
            ++rgb;
    }
    std::cout << "Total Images = " << absorber->get_ImagePlacements()->get_Count()
              << "\nGrayscale Images = " << gray << "\nRGB Images = " << rgb << std::endl;
}
```

## 도면 매트릭스 및 유효 해상도 검사

이 예제는 첫 번째 페이지 콘텐츠 스트림 내의 직접 이미지 호출을 검사합니다. Form XObject를 재귀적으로 순회하지 않으며 인라인 이미지도 보고하지 않습니다. outputFile 매개변수는 사용되지 않습니다.

1. 입력 PDF을 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 페이지 1을 선택하고 해당 [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/)를 검색합니다.
1. 항등 [Matrix](https://reference.aspose.com/pdf/cpp/aspose.pdf/matrix/)로 스택을 초기화하세요.
1. [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) 및 [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) 연산자를 추적하고 [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/) 변환을 적용합니다.
1. 이미지 리소스를 지정하는 각 [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) 연산자에 대해, 매트릭스에서 표시할 너비와 높이를 계산합니다.
1. 크기가 0인 결과는 건너뛰고, 해상도를 픽셀 크기에 72를 곱한 후 표시 크기로 나누어 계산합니다.
1. 리소스 이름, 표시 크기, 및 유효 해상도를 출력하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DOM/Matrix.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>


#include <system/io/file.h>
#include <vector>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void ExtractInformation(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto images = page->get_Resources()->get_Images();
    std::vector<SharedPtr<Matrix>> states{MakeObject<Matrix>(1, 0, 0, 1, 0, 0)};
    for (auto& op : page->get_Contents())
    {
        if (System::ExplicitCast<GSave>(op))
            states.push_back(MakeObject<Matrix>(states.back()));
        else if (System::ExplicitCast<GRestore>(op))
        {
            if (states.size() > 1)
                states.pop_back();
        }
        else if (auto concatenate = System::ExplicitCast<ConcatenateMatrix>(op))
        {
            states.back() = states.back()->Multiply(concatenate->get_Matrix());
        }
        else if (auto draw = System::ExplicitCast<Do>(op))
        {
            const auto name = draw->get_Name();
            if (images->get_Names()->Contains(name))
            {
                auto image = images->idx_get(name);
                auto& matrix = states.back();
                double width = std::hypot(matrix->get_A(), matrix->get_B());
                double height = std::hypot(matrix->get_C(), matrix->get_D());
                if (width == 0 || height == 0)
                    continue;
                std::cout << name << " image (" << width << ":" << height << "): res "
                          << image->get_Width() * 72 / width << " x " << image->get_Height() * 72 / height
                          << std::endl;
            }
        }
    }
}
```
