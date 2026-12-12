---
title: "C++에서 영화 주석 추가"
linktitle: "영화 주석 추가"
type: docs
weight: 10
url: /ko/cpp/add-movie-annotation/
description: "Aspose.PDF의 PdfContentEditor 페이사드를 사용하여 C++에서 영화 주석 추가."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfContentEditor 페이사드를 사용하여 영화 주석 추가"
Abstract: "movieFile과 제공된 표시 사각형을 사용하여 1페이지에 영화 주석 생성."
---

이 작업에는 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)를 사용하세요. 아래 예제는 원래의 C++ 코드 및 API 참조 단계를 유지합니다.

## 영화 주석 추가

movieFile 및 제공된 표시 사각형을 사용하여 1쪽에 영화 주석을 생성합니다.

1. [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 바인딩합니다.
1. [PdfContentEditor::CreateMovie()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/createmovie/)를 사용하여 영화 주석을 생성하세요.
1. 생성된 PDF를 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`와 함께 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <drawing/rectangle.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Rectangle = System::Drawing::Rectangle;

void AddMovieAnnotation(String inputFile, String movieFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->CreateMovie(Rectangle(80, 500, 220, 120), movieFile, 1);
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
