---
title: "C++에서 필드 이동"
linktitle: "필드 이동"
type: docs
weight: 50
url: /ko/cpp/move-field/
description: "Aspose.PDF의 FormEditor 페이크드를 사용한 C++에서 필드 이동."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "FormEditor 페이크드를 사용한 필드 이동"
Abstract: "필드를 사각형(200, 600, 280, 620)으로 이동합니다."
---

이 작업에 [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)을(를) 사용합니다. 아래 예제는 원래 C++ 코드 및 API 참조 단계를 그대로 유지합니다.

## 필드 이동

국가를 사각형 영역(200, 600, 280, 620)으로 이동합니다.

1. [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)에 바인딩합니다.
1. 필드 사각형을 [FormEditor::MoveField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/movefield/)로 설정하세요.
1. 결과물인 PDF를 [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void MoveField(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->MoveField(u"Country", 200, 600, 280, 620);
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
