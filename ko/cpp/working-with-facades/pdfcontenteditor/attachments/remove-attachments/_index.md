---
title: "C++에서 첨부 파일 제거"
linktitle: "첨부 파일 제거"
type: docs
weight: 50
url: /ko/cpp/remove-attachments/
description: "Aspose.PDF의 PdfContentEditor 페이스드를 사용하여 C++에서 첨부 파일 제거."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfContentEditor 페이스드를 사용한 첨부 파일 제거"
Abstract: "문서 첨부 파일 삭제."
---

이 작업에 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)를 사용합니다. 아래 예제는 원래의 C++ 코드 및 API 참조 단계를 유지합니다.

## 첨부 파일 제거

문서 첨부 파일을 삭제합니다.

1. [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 바인딩합니다.
1. [PdfContentEditor::DeleteAttachments()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/deleteattachments/)를 사용하여 문서 첨부 파일을 제거하세요.
1. 결과 PDF를 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void RemoveAttachments(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->DeleteAttachments();
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
