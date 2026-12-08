---
title: "C++에서 PDF에서 페이지 삭제"
linktitle: "PDF에서 페이지 삭제"
type: docs
weight: 20
url: /ko/cpp/delete-pages-from-pdf/
description: "Aspose.PDF 내 PdfFileEditor 파사드를 사용하여 C++로 PDF에서 페이지 삭제"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfFileEditor 파사드를 사용하여 PDF에서 페이지 삭제"
Abstract: "2페이지와 4페이지 삭제."
---

이 작업에 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)을(를) 사용합니다. 아래 예시는 원본 C++ 코드 및 API 참조 단계를 유지합니다.

## PDF에서 페이지 삭제

페이지 2와 4를 삭제합니다.

1. [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)를 생성하세요.
1. 선택된 페이지를 [PdfFileEditor::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/delete/)로 삭제하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void DeletePagesFromPdf(String inputFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    pdfEditor->Delete(inputFile, MakeArray<int32_t>({2, 4}), outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
