---
title: "C++에서 PDF를 시작 부분에서 분할"
linktitle: "PDF를 시작 부분에서 분할"
type: docs
weight: 10
url: /ko/cpp/split-pdf-from-beginning/
description: "C++에서 PDF를 시작 부분에서 분할하되, Aspose.PDF의 PdfFileEditor 페이스드를 사용함."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PDF를 시작 부분에서 분할하되, PdfFileEditor 페이스드 사용"
Abstract: "처음 세 페이지를 새 PDF로 작성."
---

이 작업에 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)를 사용합니다. 아래 예제는 원래 C++ 코드와 API 참조 단계를 그대로 유지합니다.

## PDF를 시작 부분에서 분할

첫 세 페이지를 새 PDF에 기록합니다.

1. [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)를 생성하세요.
1. [PdfFileEditor::SplitFromFirst()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/splitfromfirst/)를 사용하여 첫 페이지 범위를 기록합니다.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SplitPdfFromBeginning(String inputFile, String outputFile)
{
    auto pdfFileEditor = MakeObject<PdfFileEditor>();
    pdfFileEditor->SplitFromFirst(inputFile, 3, outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
