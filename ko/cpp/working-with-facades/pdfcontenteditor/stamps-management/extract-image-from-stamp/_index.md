---
title: "C++에서 스탬프에서 이미지 추출하기"
linktitle: "스탬프에서 이미지 추출하기"
type: docs
weight: 10
url: /ko/cpp/extract-image-from-stamp/
description: "C++에서 Aspose.PDF의 PdfContentEditor 페이ç를 사용하여 스탬프에서 이미지 추출하기."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfContentEditor 페이ç를 사용한 스탬프에서 이미지 추출하기"
Abstract: "1페이지의 스탬프를 읽고 첫 번째 스탬프 이미지를 PNG로 저장합니다. 스탬프가 없으면 오류를 발생시킵니다."
---

이 작업에는 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)를 사용하세요. 아래 예제는 원래 C++ 코드 및 API Reference 단계를 그대로 유지합니다.

## 스탬프에서 이미지 추출하기

페이지 1의 스탬프를 읽고 첫 번째 스탬프 이미지를 PNG로 저장합니다. 스탬프가 없으면 오류를 발생시킵니다.

1. [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)에 바인딩합니다.
1. [PdfContentEditor::GetStamps()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/getstamps/)를 사용하여 페이지 스탬프 정보를 읽으세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <Aspose.PDF.Cpp/Facades/StampInfo.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <drawing/image.h>
#include <drawing/imaging/image_format.h>
#include <stdexcept>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractImageFromStamp(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();
    editor->BindPdf(inputFile);
    auto infos = editor->GetStamps(1);
    if (infos->get_Length() == 0)
        throw std::runtime_error("No stamps found");
    infos->idx_get(0)->get_Image()->Save(outputFile, System::Drawing::Imaging::ImageFormat::get_Png());
}
} // namespace Facades::Examples::PDF_ContentEditor
```
