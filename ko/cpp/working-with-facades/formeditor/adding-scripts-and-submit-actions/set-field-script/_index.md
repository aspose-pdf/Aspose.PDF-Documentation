---
title: "C++로 작성된 필드 스크립트 설정"
linktitle: "필드 스크립트 설정"
type: docs
weight: 30
url: /ko/cpp/set-field-script/
description: "C++로 작성된 필드 스크립트 설정 및 Aspose.PDF 내의 FormEditor 페싸드 사용"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "FormEditor 페싸드를 사용한 필드 스크립트 설정"
Abstract: "Script_Demo_Button에 경고 스크립트를 추가한 후, 두 번째 경고 스크립트로 교체"
---

이 작업에는 [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)를 사용하세요. 아래 예제는 원래의 C++ 코드 및 API 참조 단계를 그대로 유지합니다.

## 필드 스크립트 설정

Script_Demo_Button에 알림 스크립트를 추가한 후, 이를 두 번째 알림 스크립트로 교체합니다.

1. [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)에 바인딩합니다.
1. [FormEditor::AddFieldScript()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/addfieldscript/)와 함께 필드 스크립트를 추가하세요.
1. 필드 스크립트를 [FormEditor::SetFieldScript()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/setfieldscript/)로 교체합니다.
1. 결과 PDF를 [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/)와 함께 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SetFieldScript(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->AddFieldScript(u"Script_Demo_Button", u"app.alert('Script 1 has been executed');");
    editor->SetFieldScript(u"Script_Demo_Button", u"app.alert('Script 2 has been executed');");
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
