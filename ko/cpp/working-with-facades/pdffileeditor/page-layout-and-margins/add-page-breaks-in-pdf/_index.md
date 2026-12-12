---
title: "C++에서 PDF에 페이지 나누기 추가"
linktitle: "PDF에 페이지 나누기 추가"
type: docs
weight: 20
url: /ko/cpp/add-page-breaks-in-pdf/
description: "C++에서 Aspose.PDF 내의 PdfFileEditor 페이스드를 사용하여 PDF에 페이지 나누기 추가."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfFileEditor 페이스드를 사용하여 PDF에 페이지 나누기 추가"
Abstract: "400에서 지정한 위치에 1쪽에 페이지 나누기를 삽입합니다."
---

이 작업에 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)를 사용합니다. 아래 예제는 원래의 C++ 코드 및 API 참조 단계를 유지합니다.

## PDF에 페이지 나누기 추가

페이지 1에서 400으로 지정된 위치에 페이지 나누기를 삽입합니다.

1. [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)를 생성하세요.
1. [PdfFileEditor::AddPageBreak()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/addpagebreak/)를 사용하여 페이지 나누기를 삽입합니다.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddPageBreaksInPdf(String inputFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    pdfEditor->AddPageBreak(
        inputFile, outputFile,
        MakeArray<SharedPtr<PdfFileEditor::PageBreak>>({MakeObject<PdfFileEditor::PageBreak>(1, 400)}));
}
} // namespace  Facades::Examples::PDF_FileEditor
```
