---
title: "C++에서 CheckBox 필드 생성"
linktitle: "CheckBox 필드 생성"
type: docs
weight: 10
url: /ko/cpp/create-checkbox-field/
description: "Aspose.PDF의 FormEditor 패사드를 사용하여 C++에서 CheckBox 필드 생성."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "FormEditor 패사드를 사용하여 CheckBox 필드 생성."
Abstract: "이름, 캡션 및 사각형을 지정하여 checkbox1을 페이지 1에 추가."
---

이 작업에는 [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)를 사용하세요. 아래 예제는 원래 C++ 코드 및 API 참조 단계를 그대로 유지합니다.

## 체크박스 필드 생성

page 1에 이름, 캡션 및 사각형이 있는 checkbox1을 추가합니다.

1. [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)에 바인딩합니다.
1. [FormEditor::AddField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/addfield/)를 사용하여 필드를 생성하세요.
1. 결과물인 PDF를 [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/FieldType.h>
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CreateCheckBoxField(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->AddField(FieldType::CheckBox, u"checkbox1", u"Check Box 1", 1, 240, 498, 256, 514);
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
