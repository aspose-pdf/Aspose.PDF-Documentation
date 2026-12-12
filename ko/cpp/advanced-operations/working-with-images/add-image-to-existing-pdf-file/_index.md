---
title: "C++에서 PDF에 이미지 추가"
linktitle: "이미지 추가"
type: docs
weight: 10
url: /ko/cpp/add-image-to-existing-pdf-file/
description: "Aspose.PDF for C++를 사용하여 페이지 사각형, 그리기 연산자, Flate 압축 또는 대체 텍스트를 포함하는 이미지가 들어 있는 PDF 생성"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++을 사용하여 새로운 PDF 페이지에 이미지 삽입"
Abstract: "Aspose.PDF for C++를 사용하여 이미지를 포함하는 PDF 페이지를 생성하는 방법 익히기. 예제는 페이지 사각형, 그리기 연산자, Flate 압축 및 대체 텍스트 할여 시도를 사용합니다."
---

Aspose.PDF for C++를 사용하여 페이지 사각형, 그리기 연산자, Flate 압축 또는 대체 텍스트를 포함하는 이미지가 들어 있는 PDF 생성

## 새 페이지에 이미지 추가

이 네 가지 예제에서 inputFile은 이미지 파일이며, output은 새로 생성된 PDF입니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 페이지를 추가하세요.
1. 좌표(20, 730, 120, 830)로 [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/)를 정의합니다.
1. 입력 이미지 경로와 사각형을 사용하여 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)에 [AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)를 호출하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 PDF를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;

void AddImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->AddImage(inputFile, MakeObject<Rectangle>(20, 730, 120, 830));
    document->Save(outputFile);
}
```

## PDF 연산자를 사용하여 이미지를 그립니다

행렬은 이미지를 페이지 너비에 맞게 확대/축소하고 수직 방향으로 중앙 정렬합니다. 세로로 긴 이미지는 페이지 범위를 초과하여 확장될 수 있습니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 입력 이미지 스트림을 여세요.
1. 페이지를 추가하고 크기를 842×595포인트로 설정하세요.
1. 스트림을 [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/)에 추가하고 반환된 리소스 이름을 유지합니다.
1. [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) 픽셀 종횡비를 사용하여 페이지 너비에 맞는 이미지 높이를 계산합니다.
1. [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/), [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/), [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) 및 [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) 연산자를 페이지 콘텐츠에 추가하세요.
1. 이미지 스트림을 닫으세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 PDF를 저장하세요.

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

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void AddUsingOperators(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto stream = System::IO::File::OpenRead(inputFile);
    auto page = document->get_Pages()->Add();
    page->SetPageSize(842, 595);
    auto images = page->get_Resources()->get_Images();
    auto name = images->Add(stream);
    auto image = images->idx_get(images->get_Count());
    double width = page->get_MediaBox()->get_Width();
    double height = width * image->get_Height() / image->get_Width();
    page->get_Contents()->Add(MakeObject<GSave>());
    page->get_Contents()->Add(MakeObject<ConcatenateMatrix>(
        width, 0, 0, height, 0, (page->get_MediaBox()->get_Height() - height) / 2));
    page->get_Contents()->Add(MakeObject<Do>(name));
    page->get_Contents()->Add(MakeObject<GRestore>());
    stream->Close();
    document->Save(outputFile);
}
```

## Flate 압축이 적용된 이미지를 추가합니다

고정 사각형 행렬은 비정사각형 이미지의 표시된 종횡비를 변경할 수 있습니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고, 이미지 스트림을 열며, 페이지를 추가하세요.
1. [ImageFilterType](https://reference.aspose.com/pdf/cpp/aspose.pdf/imagefiltertype/)를 Flate로 설정하여 이미지를 [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/)에 추가하세요.
1. [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/)를 추가하고, [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/)를 사용하여 이미지를 600×600포인트로 크기 조정합니다.
1. [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/)를 사용하여 지정된 리소스를 그려내고, [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/)를 사용하여 그래픽스 상태를 복원합니다.
1. 이미지 스트림을 닫으세요.
1. PDF를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImageFilterType.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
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

void AddWithFlateCompression(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto stream = System::IO::File::OpenRead(inputFile);
    auto page = document->get_Pages()->Add();
    auto name = page->get_Resources()->get_Images()->Add(stream, ImageFilterType::Flate);
    page->get_Contents()->Add(MakeObject<GSave>());
    page->get_Contents()->Add(MakeObject<ConcatenateMatrix>(600, 0, 0, 600, 0, 0));
    page->get_Contents()->Add(MakeObject<Do>(name));
    page->get_Contents()->Add(MakeObject<GRestore>());
    stream->Close();
    document->Save(outputFile);
}
```

## 이미지에 대체 텍스트 추가

이 예제는 대체 텍스트 설정을 시도하고 성공 여부를 보고합니다.PDF/UA 준수 여부는 검증하지 않습니다. TrySetAlternativeText()를 노출하는 SDK 버전을 사용하십시오.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고, 842×595포인트 크기의 페이지를 추가하세요.
1. 페이지 전체를 덮는 사각형을 사용하여 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)에서 [AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)를 호출하세요.
1. 첫 번째 [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) 리소스를 선택하고 설명과 페이지로 [TrySetAlternativeText()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/)를 호출하세요.
1. 반환된 성공 플래그를 인쇄합니다.
1. PDF를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddWithAltText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->SetPageSize(842, 595);
    page->AddImage(inputFile, MakeObject<Rectangle>(0, 0, 842, 595));
    bool added = page->get_Resources()->get_Images()->idx_get(1)->TrySetAlternativeText(
        u"Alternative text for image", page);
    std::cout << "Alternative text added: " << added << std::endl;
    document->Save(outputFile);
}
```
