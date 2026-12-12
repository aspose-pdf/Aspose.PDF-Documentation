---
title: "C++에서 열기 동작 제거"
linktitle: "열기 동작 제거"
type: docs
weight: 30
url: /ko/cpp/remove-open-action/
description: "Aspose.PDF의 PdfContentEditor 파사드를 사용하여 C++에서 열기 동작 제거."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfContentEditor 파사드를 사용하여 열기 동작 제거"
Abstract: "문서 열기 동작 제거."
---

이 작업에 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)을(를) 사용합니다. 아래 예제는 원래의 C++ 코드 및 API 참조 단계를 그대로 유지합니다.

## 열기 동작 제거

문서 열기 동작을 제거합니다.

1. [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 바인딩합니다.
1. [PdfContentEditor::RemoveDocumentOpenAction()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/removedocumentopenaction/)와 함께 열기 동작을 제거하세요.
1. 결과 PDF를 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void RemoveOpenAction(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->RemoveDocumentOpenAction();
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
