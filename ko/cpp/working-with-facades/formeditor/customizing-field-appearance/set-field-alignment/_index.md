---
title: "C++에서 필드 정렬 설정"
linktitle: "필드 정렬 설정"
type: docs
weight: 30
url: /ko/cpp/set-field-alignment/
description: "Aspose.PDF의 FormEditor 페이스드를 사용하여 C++에서 필드 정렬 설정"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "FormEditor 페이스드를 사용한 필드 정렬"
Abstract: "‘이름(First Name)’의 텍스트를 중앙 정렬."
---

이 작업에는 [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)을(를) 사용하세요. 아래 예제는 원래 C++ 코드와 API 참조 단계를 그대로 유지합니다.

## 필드 정렬 설정

이름 필드의 텍스트를 중앙 정렬합니다.

1. [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)를 생성하세요.
1. PDF 입력 필드를 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 바인딩합니다.
1. 필드 정렬을 [FormEditor::SetFieldAlignment()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/setfieldalignment/)로 설정하세요.
1. 생성된 PDF를 [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/)와 함께 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <Aspose.PDF.Cpp/Facades/FormFieldFacade.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SetFieldAlignment(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->SetFieldAlignment(u"First Name", FormFieldFacade::AlignCenter);
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
