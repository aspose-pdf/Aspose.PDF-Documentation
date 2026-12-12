---
title: "C++에서 PDF에 헤더 추가"
linktitle: "PDF에 헤더 추가"
type: docs
weight: 20
url: /ko/cpp/add-header/
description: "Aspose.PDF 내의 PdfFileStamp 파사드를 사용하여 C++에서 PDF에 헤더 추가"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfFileStamp 파사드를 사용하여 PDF에 헤더 추가"
Abstract: "마진 값을 20으로 하여 파란색 12포인트 Helvetica 헤더 추가. 마진 값을 20으로 하여 파일 스트림에서 이미지 헤더 추가. 마진 값을 20으로 하여 서식화된 텍스트로 샘플 헤더 추가."
---

이 작업에 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)을(를) 사용합니다. 아래 예제는 원래 C++ 코드와 API 참조 단계를 그대로 유지합니다.

## 마진을 포함한 헤더 추가

마진값 20을 사용하여 파란색 12포인트 헬베티카 헤더 추가.

1. 텍스트 콘텐츠와 서식을 [FormattedText](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formattedtext/)로 생성.
1. [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) 생성.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)에 바인딩.
1. [PdfFileStamp::AddHeader()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addheader/)로 헤더 추가.
1. 결과 PDF를 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`로 저장.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Facades/EncodingType.h>
#include <Aspose.PDF.Cpp/Facades/FontStyle.h>
#include <Aspose.PDF.Cpp/Facades/FormattedText.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <drawing/color.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileStamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using DrawingColor = System::Drawing::Color;

void AddHeaderWithMargins(String inputFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto text = MakeObject<FormattedText>(u"Sample Header", DrawingColor::get_Blue(), FontStyle::Helvetica,
                                          EncodingType::Winansi, true, 12.0f);
    pdfStamper->AddHeader(text, 20, 20, 20);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileStamp
```

## 이미지 헤더 추가

마진값 20을 사용하여 파일 스트림에서 이미지 헤더 추가.

1. [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) 생성.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 바인딩.
1. [PdfFileStamp::AddHeader()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addheader/)를 사용하여 헤더 추가.
1. 결과 PDF를 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileStamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddImageHeader(String inputFile, String imageFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    auto imageStream = System::IO::File::OpenRead(imageFile);

    pdfStamper->BindPdf(inputFile);
    pdfStamper->AddHeader(imageStream, 20);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileStamp
```

## 텍스트 헤더 추가

텍스트 샘플 헤더를 마진 값 20을 적용하여 서식화된 형태로 추가합니다.

1. [FormattedText](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formattedtext/)를 사용하여 텍스트 콘텐츠 및 서식을 생성하세요.
1. [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)를 생성하세요.
1. [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)(으)로 PDF 입력을 바인딩합니다.
1. [PdfFileStamp::AddHeader()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addheader/)(을)를 사용하여 헤더를 추가하세요.
1. 결과 PDF를 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/FormattedText.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileStamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddTextHeader(String inputFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto text = MakeObject<FormattedText>(u"Sample Header");
    pdfStamper->AddHeader(text, 20);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileStamp
```
