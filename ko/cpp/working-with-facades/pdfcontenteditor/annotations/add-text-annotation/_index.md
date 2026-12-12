---
title: "C++에서 텍스트 주석 추가"
linktitle: "텍스트 주석 추가"
type: docs
weight: 50
url: /ko/cpp/add-text-annotation/
description: "Aspose.PDF의 PdfContentEditor 페이사드를 사용하여 C++에서 텍스트 주석 추가."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfContentEditor 페이사드를 사용한 텍스트 주석 추가"
Abstract: "1쪽에 'Text Annotation'이라는 제목의 열린 텍스트 주석 생성."
---

이 작업에는 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)를 사용합니다. 아래 예제는 원래 C++ 코드 및 API 참조 단계를 그대로 유지합니다.

## 텍스트 주석 추가

1페이지에 ‘Text Annotation’이라는 제목의 오픈 텍스트 주석을 생성합니다.

1. [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)에 바인딩합니다.
1. [PdfContentEditor::CreateText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/createtext/)를 사용하여 텍스트 주석을 생성하세요.
1. 결과 PDF를 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`로 저장하세요.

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

void AddTextAnnotation(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->CreateText(Rectangle(100, 400, 50, 50), u"Text Annotation", u"This is a text annotation", true, u"Insert",
                       1);
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
