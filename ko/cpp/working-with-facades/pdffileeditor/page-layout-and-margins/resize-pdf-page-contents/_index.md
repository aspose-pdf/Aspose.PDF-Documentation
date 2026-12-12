---
title: "C++에서 PDF 페이지 내용 크기 조정"
linktitle: "PDF 페이지 내용 크기 조정"
type: docs
weight: 30
url: /ko/cpp/resize-pdf-page-contents/
description: "Aspose.PDF의 PdfFileEditor 파사드를 사용한 C++에서 PDF 페이지 내용 크기 조정"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfFileEditor 파사드를 사용한 PDF 페이지 내용 크기 조정"
Abstract: "1페이지와 3페이지의 내용을 가로 400, 세로 750의 치수로 크기 조정합니다. ResizeContents가 false를 반환하면 오류를 발생시킵니다. 1페이지와 2페이지의 내용을 양쪽 각 면에 대해 10의 퍼센트 기반 마진으로 크기 조정합니다."
---

이 작업에는 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)를 사용합니다. 아래 예제는 원래의 C++ 코드 및 API 참조 단계를 그대로 유지합니다.

## PDF 페이지 내용 크기 조정

페이지 1과 3의 콘텐츠를 가로 400, 세로 750의 치수를 사용하여 크기 조정합니다. ResizeContents 함수가 false를 반환하면 오류를 발생시킵니다.

1. [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)를 생성하세요.
1. [PdfFileEditor::ResizeContents()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/resizecontents/)를 사용하여 페이지 콘텐츠의 크기를 조정합니다.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <stdexcept>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ResizePdfPageContents(String inputFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    if (!pdfEditor->ResizeContents(inputFile, outputFile, MakeArray<int32_t>({1, 3}), 400, 750))
    {
        throw std::runtime_error("Failed to resize PDF page contents.");
    }
}
} // namespace  Facades::Examples::PDF_FileEditor
```

## 퍼센트 기반 여백을 사용하여 콘텐츠의 크기를 조정합니다

페이지 1과 2의 각 측면에 10%의 퍼센트 기반 여백을 사용하여 콘텐츠의 크기를 조정합니다.

1. [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)를 생성하세요.
1. [PdfFileEditor::ResizeContents()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/resizecontents/)를 사용하여 페이지 콘텐츠의 크기를 조정합니다.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ResizePdfPageContents2(String inputFile, String outputFile)
{
    auto fileEditor = MakeObject<PdfFileEditor>();

    auto parameters = MakeObject<PdfFileEditor::ContentsResizeParameters>(

        PdfFileEditor::ContentsResizeValue::Percents(10),

        nullptr,

        PdfFileEditor::ContentsResizeValue::Percents(10),

        PdfFileEditor::ContentsResizeValue::Percents(10),

        nullptr,

        PdfFileEditor::ContentsResizeValue::Percents(10));

    fileEditor->ResizeContents(inputFile, outputFile, MakeArray<int32_t>({1, 2}), parameters);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
