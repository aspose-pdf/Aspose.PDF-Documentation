---
title: "C++에서 PDF에서 이미지 추출"
linktitle: "PDF에서 이미지 추출"
type: docs
weight: 20
url: /ko/cpp/extract-images-from-the-pdf-file/
description: "Aspose.PDF for C++를 사용하여 PDF 페이지에 포함된 이미지 리소스를 JPEG로 저장"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 이미지를 JPEG로 저장"
Abstract: "Aspose.PDF for C++를 사용하여 PDF 페이지의 첫 번째 이미지 리소스에 접근하는 방법을 익히세요. 이 예제는 해당 XImage를 JPEG 인코딩을 사용하여 출력 스트림에 저장합니다."
---

Aspose.PDF for C++를 사용하여 PDF 페이지에 포함된 이미지 리소스를 JPEG로 저장

## 1번 페이지에서 첫 번째 이미지 추출

첫 번째 페이지 리소스 컬렉션에서 하나의 이미지를 내보냅니다.

입력에는 1페이지와 그 안에 적어도 하나의 이미지 리소스가 있어야 합니다. 예제는 모든 이미지를 반복하지 않습니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 1페이지를 선택하고 해당 첫 번째 [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) 리소스를 검색합니다.
1. 쓰기 가능한 출력 스트림을 여세요.
1. JPEG 인코딩을 사용하여 이미지를 저장하세요.
1. 스트림을 닫으세요.

```cpp
#include <system/io/file.h>
#include <drawing/imaging/image_format.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ExtractImage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto xImage = document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->idx_get(1);

    auto outputImage = System::IO::File::OpenWrite(outputFile);

    xImage->Save(outputImage, System::Drawing::Imaging::ImageFormat::get_Jpeg());
    outputImage->Close();
}
```
