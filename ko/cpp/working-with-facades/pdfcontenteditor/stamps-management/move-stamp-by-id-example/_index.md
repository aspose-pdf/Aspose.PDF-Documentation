---
title: "C++에서 ID를 사용하여 스탬프 이동"
linktitle: "ID를 사용하여 스탬프 이동"
type: docs
weight: 80
url: /ko/cpp/move-stamp-by-id-example/
description: "C++에서 Aspose.PDF 내의 PdfContentEditor 페이사드를 사용하여 ID로 스탬프 이동."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfContentEditor 페이사드를 사용하여 ID로 스탬프 이동"
Abstract: "1페이지의 스탬프 ID 1을 (200, 200) 위치로 이동."
---

이 작업에는 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)을(를) 사용하세요. 아래 예제는 원래 C++ 코드와 API 참조 단계를 그대로 유지합니다.

## ID로 스탬프 이동

1페이지의 스탬프 ID 1을 (200, 200)로 이동합니다.

1. [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)에 바인딩합니다.
1. 식별자로 [PdfContentEditor::MoveStampById()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/movestampbyid/)와 함께 스탬프를 이동하세요.
1. 결과 PDF를 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void MoveStampById(String inputFile, String outputFile)
{
    auto pdfContentEditor = MakeObject<PdfContentEditor>();

    pdfContentEditor->BindPdf(inputFile);

    int pageId = 1;
    int stampId = 1;
    double x = 200;
    double y = 200;

    pdfContentEditor->MoveStampById(pageId, stampId, x, y);

    pdfContentEditor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
