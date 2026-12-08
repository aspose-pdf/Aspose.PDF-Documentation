---
title: "C++에서 PDF를 단일 페이지로 분할"
linktitle: "PDF를 단일 페이지로 분할"
type: docs
weight: 30
url: /ko/cpp/split-pdf-into-single-pages/
description: "Aspose.PDF 내의 PdfFileEditor 페이스드를 사용하여 C++로 PDF를 단일 페이지로 분할"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfFileEditor 페이스드를 사용하여 PDF를 단일 페이지로 분할"
Abstract: "outputFilePattern를 사용하여 PDF를 개별 페이지로 분할"
---

이 작업에 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)를 사용합니다. 아래 예제는 원래의 C++ 코드 및 API 참조 단계를 유지합니다.

## PDF를 단일 페이지로 분할

outputFilePattern를 사용하여 PDF를 개별 페이지로 분할합니다.

1. [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)를 생성하세요.
1. [PdfFileEditor::SplitToPages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/splittopages/)를 사용하여 개별 페이지 파일을 작성합니다.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SplitPdfIntoSinglePages(String inputFile, String outputFilePattern)
{
    auto pdfFileEditor = MakeObject<PdfFileEditor>();
    pdfFileEditor->SplitToPages(inputFile, outputFilePattern);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
