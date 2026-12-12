---
title: "C++에서 내부 필드 복사"
linktitle: "내부 필드 복사"
type: docs
weight: 20
url: /ko/cpp/copy-inner-field/
description: "Aspose.PDF 내의 FormEditor 페이스드를 사용한 C++ 내부 필드 복사."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "FormEditor 페이스드를 사용한 내부 필드 복사"
Abstract: "2쪽 지정 좌표로 이름을 이름으로 복사."
---

이 작업에 [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)을(를) 사용합니다. 아래 예제는 원래 C++ 코드 및 API 참조 단계를 그대로 유지합니다.

## 내부 필드 복사

첫페이지의 지정된 좌표에 첫 번째 이름을 복사하여 첫 번째 이름에 붙여넣습니다.

1. [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)에 바인딩합니다.
1. 문서 내의 필드를 [FormEditor::CopyInnerField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/copyinnerfield/)로 복사하세요.
1. 생성된 PDF를 [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CopyInnerField(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->CopyInnerField(u"First Name", u"First Name Copy", 2, 200, 600);
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
