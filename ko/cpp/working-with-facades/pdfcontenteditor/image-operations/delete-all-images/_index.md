---
title: "C++에서 PDF의 모든 이미지 삭제"
linktitle: "PDF에서 모든 이미지 삭제"
type: docs
weight: 10
url: /ko/cpp/delete-all-images/
description: "C++에서 Aspose.PDF의 PdfContentEditor 페이스드를 사용하여 PDF의 모든 이미지 삭제"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfContentEditor 페이스드를 사용하여 PDF의 모든 이미지 삭제"
Abstract: "인수 없이 DeleteImage()를 호출하여 바인딩된 PDF에서 이미지를 제거합니다."
---

이 작업에 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)를 사용합니다. 아래 예제는 원래의 C++ 코드와 API 참조 단계를 그대로 유지합니다.

## 이미지 삭제

PDF를 인자 없이 Call DeleteImage()하여 바인딩된 이미지를 제거합니다.

1. [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 바인딩합니다.
1. [PdfContentEditor::DeleteImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/deleteimage/)를 사용하여 이미지를 삭제하세요.
1. 결과 PDF를 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void DeleteImages(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->DeleteImage();
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
