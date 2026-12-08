---
title: "C++에서 인덱스로 스탬프 이동"
linktitle: "인덱스로 스탬프 이동"
type: docs
weight: 90
url: /ko/cpp/move-stamp-by-index/
description: "Aspose.PDF 내의 PdfContentEditor 파사드를 사용한 C++에서 인덱스로 스탬프 이동."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfContentEditor 파사드를 사용한 인덱스로 스탬프 이동"
Abstract: "페이지 1의 스탬프 인덱스 0을 (200, 200)으로 이동."
---

이 작업에는 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)를 사용하세요. 아래 예제는 원래의 C++ 코드 및 API 참조 단계를 그대로 유지합니다.

## 스탬프 위치 변경

1페이지의 인덱스 0 스탬프를 (200, 200)로 이동합니다.

1. [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 바인딩합니다.
1. [PdfContentEditor::MoveStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/movestamp/)로 인덱스를 사용하여 스탬프를 이동하세요.
1. 결과물 PDF를 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ChangeStampPosition(String inputFile, String outputFile)
{
    auto pdfContentEditor = MakeObject<PdfContentEditor>();

    pdfContentEditor->BindPdf(inputFile);

    int pageId = 1;
    int stampIndex = 0;
    double x = 200;
    double y = 200;

    pdfContentEditor->MoveStamp(pageId, stampIndex, x, y);

    pdfContentEditor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
