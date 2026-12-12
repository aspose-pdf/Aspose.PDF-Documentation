---
title: "C++에서 필드 제거"
linktitle: "필드 제거"
type: docs
weight: 60
url: /ko/cpp/remove-field/
description: "Aspose.PDF의 FormEditor 페사드를 사용하여 C++에서 필드 제거."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "FormEditor 페사드를 사용하여 필드 제거"
Abstract: "PDF에서Country 필드 제거."
---

이 작업에 [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)를 사용합니다. 아래 예제는 원래의 C++ 코드 및 API 참조 단계를 그대로 유지합니다.

## 필드 제거

PDF에서 국가 필드를 제거합니다.

1. [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 바인딩합니다.
1. [FormEditor::RemoveField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/removefield/)와 연결된 필드를 제거하세요.
1. 결과 PDF를 [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/)와 함께 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void RemoveField(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->RemoveField(u"Country");
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
