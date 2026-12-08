---
title: "C++에서 PDF에 페이지 삽입"
linktitle: "PDF에 페이지 삽입"
type: docs
weight: 40
url: /ko/cpp/insert-pages-into-pdf/
description: "C++에서 Aspose.PDF의 PdfFileEditor facade를 사용하여 PDF에 페이지 삽입."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfFileEditor Facade를 사용하여 PDF에 페이지 삽입"
Abstract: "sampleFile에서 1페이지와 2페이지를 입력 문서의 2페이지 뒤에 삽입."
---

이 작업에 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)을(를) 사용합니다. 아래 예제는 원래의 C++ 코드 및 API 참조 단계를 유지합니다.

## PDF에 페이지 삽입

샘플 파일의 1쪽과 2쪽을 입력 문서의 2쪽 뒤에 삽입합니다.

1. [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)를 생성하세요.
1. 소스 페이지를 [PdfFileEditor::Insert()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/insert/)를 사용하여 삽입합니다.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void InsertPagesIntoPdf(String inputFile, String sampleFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    pdfEditor->Insert(inputFile, 2, sampleFile, MakeArray<int32_t>({1, 2}), outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
