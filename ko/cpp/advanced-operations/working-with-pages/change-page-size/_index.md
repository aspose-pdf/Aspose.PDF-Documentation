---
title: "C++에서 PDF 페이지 크기 읽기 및 변경"
linktitle: "페이지 크기 변경"
type: docs
weight: 30
url: /ko/cpp/change-page-size/
description: "PDF 페이지 치수를 읽고 회전 유무에 따른 사각형을 비교하며, Aspose.PDF for C++를 사용해 페이지 크기를 설정합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 치수 검사 및 페이지 크기 설정"
Abstract: "PDF 페이지 치수 읽기 및 Aspose.PDF for C++를 사용해 회전 유무에 따른 페이지 사각형 비교 방법 학습. 크기 조정 예제는 첫 번째 페이지의 치수를 설정합니다."
---

PDF 페이지 치수를 읽고 회전 유무에 따른 사각형을 비교하며, Aspose.PDF for C++를 사용해 페이지 크기를 설정합니다.

## 첫 번째 페이지 크기 읽기

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 형식으로 여세요.
1. 1페이지를 선택하고 [GetPageRect()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/getpagerect/)를 true 값으로 호출하세요.
1. [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/)의 너비와 높이를 인쇄합니다.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageSize(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto rectangle = document->get_Pages()->idx_get(1)->GetPageRect(true);
    std::cout << rectangle->get_Width() << " : " << rectangle->get_Height() << std::endl;
}
```

## 페이지 크기와 회전 비교

회전 변경은 메모리 내에서만 수행되며, 이 함수는 PDF를 저장하지 않습니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 형식으로 여세요.
1. [Rotation](https://reference.aspose.com/pdf/cpp/aspose.pdf/rotation/)를 사용하여 1페이지의 회전을 on90으로 설정하세요.
1. [GetPageRect()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/getpagerect/)를 false 값으로 호출하고 치수를 인쇄합니다.
1. [GetPageRect()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/getpagerect/)를 true와 함께 호출하고 차원을 출력하세요.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rotation.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageSizeRotation(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto page = document->get_Pages()->idx_get(1);
    page->set_Rotate(Rotation::on90);
    auto rectangle = page->GetPageRect(false);
    std::cout << rectangle->get_Width() << " : " << rectangle->get_Height() << std::endl;
    rectangle = page->GetPageRect(true);
    std::cout << rectangle->get_Width() << " : " << rectangle->get_Height() << std::endl;
}
```

## 첫 번째 페이지 크기 설정

차원은 PDF 포인트 단위입니다. 이는 기존 페이지 콘텐츠를 명시적으로 확대/축소하지 않고 페이지 기하 구조를 변경합니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 첫 번째 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)를 선택하고 그 페이지-박스 치수를 인쇄합니다.
1. 너비 597.6과 높이 842.4로 [SetPageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/setpagesize/)를 호출하세요.
1. 결과 페이지-박스 치수를 인쇄합니다.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 결과를 저장하세요.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SetPageSize(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto page = document->get_Pages()->idx_get(1);
    std::cout << "Before set" << std::endl;
    std::cout << "CropBox: " << page->get_CropBox()->get_Width() << " x " << page->get_CropBox()->get_Height() << std::endl;
    std::cout << "TrimBox: " << page->get_TrimBox()->get_Width() << " x " << page->get_TrimBox()->get_Height() << std::endl;
    std::cout << "ArtBox: " << page->get_ArtBox()->get_Width() << " x " << page->get_ArtBox()->get_Height() << std::endl;
    std::cout << "BleedBox: " << page->get_BleedBox()->get_Width() << " x " << page->get_BleedBox()->get_Height() << std::endl;
    std::cout << "MediaBox: " << page->get_MediaBox()->get_Width() << " x " << page->get_MediaBox()->get_Height() << std::endl;
    page->SetPageSize(597.6, 842.4);
    std::cout << "After set" << std::endl;
    std::cout << "CropBox: " << page->get_CropBox()->get_Width() << " x " << page->get_CropBox()->get_Height() << std::endl;
    std::cout << "TrimBox: " << page->get_TrimBox()->get_Width() << " x " << page->get_TrimBox()->get_Height() << std::endl;
    std::cout << "ArtBox: " << page->get_ArtBox()->get_Width() << " x " << page->get_ArtBox()->get_Height() << std::endl;
    std::cout << "BleedBox: " << page->get_BleedBox()->get_Width() << " x " << page->get_BleedBox()->get_Height() << std::endl;
    std::cout << "MediaBox: " << page->get_MediaBox()->get_Width() << " x " << page->get_MediaBox()->get_Height() << std::endl;
    document->Save(outputFile);
}
```
