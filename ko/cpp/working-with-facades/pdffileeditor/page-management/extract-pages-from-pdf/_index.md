---
title: "C++에서 PDF에서 페이지 추출"
linktitle: "PDF에서 페이지 추출"
type: docs
weight: 30
url: /ko/cpp/extract-pages-from-pdf/
description: "Aspose.PDF의 PdfFileEditor facade를 사용한 C++에서 PDF에서 페이지 추출"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfFileEditor Facade를 사용한 PDF에서 페이지 추출"
Abstract: "1, 4, 3의 순서로 페이지 추출"
---

이 작업에 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)를 사용합니다. 아래 예제는 원래의 C++ 코드 및 API 참조 단계를 유지합니다.

## PDF에서 페이지 추출

페이지를 1, 4, 3 순서로 추출합니다.

1. [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)를 생성하세요.
1. [PdfFileEditor::Extract()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/extract/)를 사용하여 선택한 페이지를 추출하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractPagesFromPdf(String inputFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    pdfEditor->Extract(inputFile, MakeArray<int32_t>({1, 4, 3}), outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
