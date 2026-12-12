---
title: "PDF를 끝까지 C++로 분할"
linktitle: "PDF를 끝까지 분할"
type: docs
weight: 40
url: /ko/cpp/split-pdf-to-end/
description: "PDF를 끝까지 C++로 분할하며, Aspose.PDF 내의 PdfFileEditor 파사드 사용"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfFileEditor 파사드와 함께 PDF를 끝까지 분할"
Abstract: "2페이지부터 끝까지의 페이지를 새 PDF에 기록"
---

이 작업에 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)를 사용합니다. 아래 예시는 원래의 C++ 코드 및 API 참조 단계를 유지합니다.

## PDF를 끝까지 분할

2페이지부터 끝까지의 페이지를 새로운 PDF에 쓰세요.

1. [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)를 생성하세요.
1. [PdfFileEditor::SplitToEnd()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/splittoend/)를 사용하여 끝 페이지 범위를 쓰세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SplitPdfToEnd(String inputFile, String outputFile)
{
    auto pdfFileEditor = MakeObject<PdfFileEditor>();
    pdfFileEditor->SplitToEnd(inputFile, 2, outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
