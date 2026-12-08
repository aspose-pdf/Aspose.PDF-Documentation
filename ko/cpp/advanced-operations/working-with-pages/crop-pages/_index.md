---
title: "C++에서 PDF 페이지 잘라내기"
linktitle: "페이지 잘라내기"
type: docs
weight: 40
url: /ko/cpp/crop-pages/
description: "Aspose.PDF for C++를 사용하여 PDF 페이지 박스 변경 또는 첫 번째 페이지를 검색된 첫 번째 이미지 배치 영역으로 잘라내기."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 페이지 박스 설정 및 이미지 경계로 잘라내기"
Abstract: "Aspose.PDF for C++를 사용하여 PDF 페이지 박스를 지정된 사각형으로 변경하는 방법을 알아보세요. 또 다른 예제는 첫 번째 페이지를 검색된 첫 번째 이미지 배치 영역으로 잘라냅니다."
---

Aspose.PDF for C++를 사용하여 PDF 페이지 박스 변경 또는 첫 번째 페이지를 검색된 첫 번째 이미지 배치 영역으로 잘라내기.

## 페이지 박스를 사각형으로 설정하기

예제는 MediaBox를 변경하지 않습니다. 페이지 상자 변경은 보이는 영역 또는 인쇄 영역에만 영향을 미치며, 상자 밖의 콘텐츠를 제거하지 않습니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 제공된 좌표를 사용하여 [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/)를 생성하세요.
1. 첫 번째 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)에 CropBox, TrimBox, ArtBox, BleedBox를 설정하세요.
1. 결과를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;

void CropPage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto newBox = MakeObject<Rectangle>(200, 220, 2170, 1520, true);
    document->get_Pages()->idx_get(1)->set_CropBox(newBox);
    document->get_Pages()->idx_get(1)->set_TrimBox(newBox);
    document->get_Pages()->idx_get(1)->set_ArtBox(newBox);
    document->get_Pages()->idx_get(1)->set_BleedBox(newBox);
    document->Save(outputFile);
}
```

## 첫 번째 이미지 배치 영역으로 자르기

이는 첫 번째 이미지 배치 영역만 자르며, 모든 텍스트, 이미지 또는 기타 콘텐츠에 대한 외곽 경계 상자를 계산하지 않습니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/)를 생성하고 1페이지를 처리합니다.
1. 이미지 배치가 존재하는 경우, 해당 직사각형을 첫 번째 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) CropBox에 할당합니다.
1. 그렇지 않은 경우, 이미지를 찾지 못했다는 메시지를 출력합니다.
1. 결과를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void CropPageByContent(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto absorber = MakeObject<ImagePlacementAbsorber>();
    document->get_Pages()->idx_get(1)->Accept(absorber);
    if (absorber->get_ImagePlacements()->get_Count() > 0) {
        document->get_Pages()->idx_get(1)->set_CropBox(absorber->get_ImagePlacements()->idx_get(1)->get_Rectangle());
    } else {
        std::cout << "No images found on the first page" << std::endl;
    }
    document->Save(outputFile);
}
```
