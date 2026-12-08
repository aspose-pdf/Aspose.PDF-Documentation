---
title: "C++에서 PDF 문서 비교"
linktitle: "PDF 비교"
type: docs
weight: 130
url: /ko/cpp/compare-pdf-documents/
description: "C++에서 PDF 페이지 및 전체 문서를 측면 나란히 배치된 PDF 출력, 그래픽 보고서 및 PNG 차이 이미지와 함께 비교"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 페이지 및 문서 차이점 찾기"
Abstract: "선택한 페이지 또는 전체 PDF 문서를 Aspose.PDF for C++와 함께 비교하는 방법을 배워보세요. 측면 나란히 배치된 비교, 그래픽 PDF 보고서, PNG 이미지를 사용하여 차이점을 검토하세요."
---

Aspose.PDF for C++는 선택한 PDF 페이지 또는 전체 문서를 비교할 수 있는 API를 제공합니다. 마킹된 페이지 쌍에는 [SideBySidePdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/)를 사용하고, 이미지 기반 차이점 및 그래픽 PDF 보고서에는 [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/)를 사용하세요.

다음 예제는 입력 및 출력 파일 경로를 수락합니다. 프로젝트를 구성하여 Aspose.PDF for C++를 포함하고 링크하며, 함수를 실행하기 전에 출력 디렉터리를 생성하세요.

## 페이지 비교 및 차이 이미지 내보내기

각 입력 문서(PDF)의 첫 번째 페이지 간의 그래픽 차이를 PNG 이미지로 내보냅니다. 이 예제는 또한 재구성된 대상 이미지도 저장합니다.

1. 두 입력 PDF를 각각 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 객체로 여세요.
1. [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/)를 생성하고 각 문서에서 1페이지를 선택하세요.
1. [GetDifference()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/)를 호출하여 [ImagesDifference](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/) 객체를 가져오세요.
1. DifferenceToImage()를 사용하여 차이 이미지를 생성하며, 변경된 부분은 빨간색, 배경은 흰색으로 표시하세요.
1. 차이 이미지를 PNG로 저장하세요.
1. GetDestinationImage()로 대상 이미지를 가져와 PNG로 저장하세요.
1. Dispose()와의 비교 결과를 해제합니다.

```cpp

#include <iostream>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Comparison/GraphicalComparison/GraphicalPdfComparer.h>
#include <Aspose.PDF.Cpp/Comparison/GraphicalComparison/ImagesDifference.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Comparison;

void ComparePdfWithGetDifferenceMethod(System::String inputFile1, System::String inputFile2,
    System::String diffOutputFile, System::String destinationOutputFile)
{
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto comparer = MakeObject<GraphicalPdfComparer>();
    auto imagesDifference = comparer->GetDifference(document1->get_Pages()->idx_get(1),
        document2->get_Pages()->idx_get(1));

    auto differenceImage = imagesDifference->DifferenceToImage(Color::get_Red(), Color::get_White());
    differenceImage->Save(diffOutputFile, System::Drawing::Imaging::ImageFormat::get_Png());
    auto destinationImage = imagesDifference->GetDestinationImage();
    destinationImage->Save(destinationOutputFile, System::Drawing::Imaging::ImageFormat::get_Png());
    imagesDifference->Dispose();

    std::cout << "Difference images saved to " << diffOutputFile << " and " << destinationOutputFile << std::endl;
}
```

## 특정 페이지를 나란히 비교합니다

각 PDF의 첫 번째 페이지를 비교하고, 표시된 페이지를 출력 PDF로 저장합니다. 두 입력 문서는 각각 최소 한 페이지 이상 포함해야 합니다.

페이지 컬렉션의 인덱스는 1부터 시작합니다. 선택한 인덱스를 변경하여 다른 두 페이지 쌍을 비교할 수 있습니다. 출력 결과를 양쪽 페이지를 나란히 확인할 수 있는 2페이지 뷰로 열어보세요.

1. 입력 PDF 두 개를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 객체로 각각 여세요.
1. [SideBySideComparisonOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/)를 생성하세요.
1. 추가 변경 표시를 활성화하고, [ComparisonMode](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/)의 옵션에서 IgnoreSpaces를 설정합니다.
1. 각 문서에서 1페이지를 선택하세요.
1. 선택한 페이지, 출력 경로 및 옵션을 [SideBySidePdfComparer::Compare()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/compare/)에 전달하세요.

```cpp

#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySideComparisonOptions.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySidePdfComparer.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Comparison;

void ComparingSpecificPages(System::String inputFile1, System::String inputFile2, System::String outputFile)
{
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto options = MakeObject<SideBySideComparisonOptions>();
    options->set_AdditionalChangeMarks(true);
    options->set_ComparisonMode(ComparisonMode::IgnoreSpaces);

    SideBySidePdfComparer::Compare(document1->get_Pages()->idx_get(1),
        document2->get_Pages()->idx_get(1), outputFile, options);

    std::cout << "Specific pages comparison saved to " << outputFile << std::endl;
}
```

## 전체 PDF 문서를 그래픽적으로 비교합니다

두 문서 간의 그래픽적 차이를 강조하는 PDF 보고서를 생성합니다. 보고서를 생성하기 전에 비교 민감도, 강조 색상, 렌더링 해상도를 설정하십시오.

1. 입력 PDF 두 개를 각각 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 개체로 여세요.
1. [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/)를 생성하세요.
1. 비교 임계값을 3.0퍼센트로 설정하고 강조 색상을 파란색으로 지정하세요.
1. [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)를 사용하여 해상도를 300 dpi로 설정하세요.
1. 두 문서와 출력 파일 경로를 사용하여 [CompareDocumentsToPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/)를 호출하세요.

```cpp

#include <iostream>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <Aspose.PDF.Cpp/Comparison/GraphicalComparison/GraphicalPdfComparer.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Comparison;

void ComparePdfWithCompareDocumentsToPdfMethod(System::String inputFile1, System::String inputFile2,
    System::String outputFile)
{
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto comparer = MakeObject<GraphicalPdfComparer>();
    comparer->set_Threshold(3.0);
    comparer->set_Color(Color::get_Blue());
    comparer->set_Resolution(MakeObject<Devices::Resolution>(300));
    comparer->CompareDocumentsToPdf(document1, document2, outputFile);

    std::cout << "Graphical comparison saved to " << outputFile << std::endl;
}
```

## 전체 문서를 나란히 비교합니다

두 PDF 파일을 페이지별로 비교하고 마크된 결과를 단일 PDF 파일로 저장합니다. 출력은 첫 번째 및 두 번째 문서의 페이지를 번갈아 표시합니다.

1. 두 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 개체로 모두 열기.
1. [SideBySideComparisonOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/) 생성하기.
1. 추가 변경 표시를 활성화하고 [ComparisonMode](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/)를 공백 무시(IgnoreSpaces)로 설정하기.
1. 두 문서와 출력 경로, 옵션을 모두 [SideBySidePdfComparer::Compare()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/compare/)에 전달하세요.
1. 결과로 생성된 PDF를 두 페이지 보기 모드로 열어 서로 대응하는 페이지를 나란히 검토합니다.

```cpp

#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySideComparisonOptions.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySidePdfComparer.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Comparison;

void ComparingEntireDocuments(System::String inputFile1, System::String inputFile2, System::String outputFile)
{
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto options = MakeObject<SideBySideComparisonOptions>();
    options->set_AdditionalChangeMarks(true);
    options->set_ComparisonMode(ComparisonMode::IgnoreSpaces);

    SideBySidePdfComparer::Compare(document1, document2, outputFile, options);

    std::cout << "Entire document comparison saved to " << outputFile << std::endl;
}
```
