---
title: "C++에서 PDF에 이미지 스탬프 추가"
linktitle: "이미지 스탬프"
type: docs
weight: 100
url: /ko/cpp/image-stamps-in-pdf-page/
description: "위치, 크기, 회전, 불투명도 또는 품질 설정을 사용하여 이미지 스탬프를 추가하고, Aspose.PDF for C++를 사용하여 플로팅 박스 배경 이미지를 추가합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 이미지 스탬프의 위치 및 스타일 설정"
Abstract: "Aspose.PDF for C++를 사용하여 이미지 스탬프의 위치, 치수, 회전, 불투명도 및 품질을 구성하는 방법을Learn 합니다. 예제에서는 플로팅 박스를 통해 배경 이미지를 추가하기도 합니다."
---

위치, 크기, 회전, 불투명도 또는 품질 설정을 사용하여 이미지 스탬프를 추가하고, Aspose.PDF for C++를 사용하여 플로팅 박스 배경 이미지를 추가합니다.

## 위치 지정된 이미지 스탬프 추가

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. imageFile에서 [ImageStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/imagestamp/)를 생성하세요.
1. 배경 모드, 위치, 치수, 회전 및 불투명도를 설정하세요.
1. 1페이지에서 [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/)를 호출하세요.
1. 결과를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImageStamp.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rotation.h>

using namespace System;
using namespace Aspose::Pdf;

void AddImageStamp(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto imageStamp = MakeObject<ImageStamp>(imageFile);
    imageStamp->set_Background(true);
    imageStamp->set_XIndent(100);
    imageStamp->set_YIndent(100);
    imageStamp->set_Height(300);
    imageStamp->set_Width(300);
    imageStamp->set_Rotate(Rotation::on270);
    imageStamp->set_Opacity(0.5);

    document->get_Pages()->idx_get(1)->AddStamp(imageStamp);
    document->Save(outputFile);
}
```

## 이미지 스탬프 품질을 설정합니다

저품질 설정은 이미지 외관에 영향을 줄 수 있습니다. 저장된 출력 내용을 검토하십시오.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 이미지 파일에서 [ImageStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/imagestamp/)를 생성하세요.
1. 품질을 10으로 설정하세요.
1. 1페이지에서 [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/)를 호출하세요.
1. 결과를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImageStamp.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddImageStampWithQualityControl(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto imageStamp = MakeObject<ImageStamp>(imageFile);
    imageStamp->set_Quality(10);
    document->get_Pages()->idx_get(1)->AddStamp(imageStamp);
    document->Save(outputFile);
}
```

## 플로팅-박스 배경 이미지 추가

여기서는 AddStamp()를 호출하는 대신 문단 기반의 플로팅 박스를 추가합니다.

1. 입력 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)(으)로 여세요.
1. 1페이지를 선택하고 200×100 크기의 [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/)를 생성하세요.
1. 위치, 정렬, 텍스트 및 테두리를 구성하세요.
1. [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/)를 생성하고 이를 BackgroundImage로 지정하세요.
1. 배경 색상을 설정하고, 페이지 문단에 이 박스를 추가하세요.
1. 결과를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddImageAsBackgroundInFloatingBox(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto page = document->get_Pages()->idx_get(1);
    auto box = MakeObject<FloatingBox>(200.0f, 100.0f);
    box->set_Left(40);
    box->set_Top(80);
    box->set_HorizontalAlignment(HorizontalAlignment::Center);
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Text in Floating Box"));
    box->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Red()));

    auto image = MakeObject<Image>();
    image->set_File(imageFile);
    box->set_BackgroundImage(image);
    box->set_BackgroundColor(Color::get_Yellow());
    page->get_Paragraphs()->Add(box);

    document->Save(outputFile);
}
```
