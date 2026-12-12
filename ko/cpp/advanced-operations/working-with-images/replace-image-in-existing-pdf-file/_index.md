---
title: "C++에서 PDF의 이미지 교체"
linktitle: "이미지 교체"
type: docs
weight: 40
url: /ko/cpp/replace-image-in-existing-pdf-file/
description: "Aspose.PDF for C++를 사용하여 첫 번째 PDF 페이지에서 이미지 리소스 또는 감지된 첫 번째 이미지 배치를 교체합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 이미지 리소스 및 배치 업데이트"
Abstract: "PDF 페이지의 첫 번째 이미지 리소스 또는 감지된 첫 번째 이미지 배치를 Aspose.PDF for C++로 교체하는 방법을 알아봅니다. 두 예제 모두 입력 PDF 디렉터리에서 대체 JPEG를 로드하고 업데이트된 문서를 저장합니다."
---

Aspose.PDF for C++를 사용하여 첫 번째 PDF 페이지에서 이미지 리소스 또는 감지된 첫 번째 이미지 배치를 교체합니다.

## 이미지 리소스 교체

입력 파일의 1페이지 인덱스 1에 이미지 리소스가 반드시 포함되어야 합니다. 리소스를 교체하면 해당 리소스를 사용하는 모든 배치에 영향을 미칠 수 있습니다.

1. 입력 파일 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 입력 PDF 디렉터리에서 sample_new.jpg을(를) 여세요.
1. 첫 번째 페이지 [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/)을(를) 선택하고 [Replace(1, stream)](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/)을(를) 호출하세요.
1. PDF을(를) [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.
1. 교체용 이미지 스트림을 닫으세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void ReplaceImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto stream = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample_new.jpg"));
    document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->Replace(1, stream);
    document->Save(outputFile);
    stream->Close();
}
```

## 첫 번째로 검출된 이미지 배치를 교체합니다

배치를 찾을 수 없는 경우, PDF는 교체 없이 저장됩니다. 샘플은 배치를 확인하기 전에 교체 파일을 엽니다.

1. PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. PDF 디렉터리에서 sample_new.jpg를 여세요.
1. 페이지 1을 [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/)로 방문하세요.
1. 배치가 존재하면, 첫 번째 [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/)에 스트림으로 [Replace()](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/)를 호출합니다.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)와 함께 PDF를 저장하세요.
1. 대체 이미지 스트림을 닫으세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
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


void ReplaceWithAbsorber(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto stream = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample_new.jpg"));
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    document->get_Pages()->idx_get(1)->Accept(absorber);
    if (absorber->get_ImagePlacements()->get_Count() > 0)
        absorber->get_ImagePlacements()->idx_get(1)->Replace(stream);
    document->Save(outputFile);
    stream->Close();
}
```
