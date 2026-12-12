---
title: "C++에서 필드 값 가져오기"
linktitle: "필드 값 가져오기"
type: docs
weight: 50
url: /ko/cpp/get-field-values/
description: "Aspose.PDF의 Form 페이사드를 사용하여 C++에서 필드 값 가져오기."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Form 페이사드를 사용한 필드 값 가져오기"
Abstract: "필드 이름 나열 및 각 필드의 현재 값 출력."
---

이 작업에는 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)를 사용하세요. 아래 예제는 원래의 C++ 코드 및 API 참조 단계를 그대로 유지합니다.

## 폼 필드 검사

필드 이름을 열거하고 각 필드의 현재 값을 출력합니다.

1. [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)에 바인딩합니다.
1. [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)를 통해 필드 이름을 읽으세요.
1. [Form::GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/getfield/)를 사용하여 각 필드 값을 읽으세요.
1. 예제에 표시된 결과 또는 진단 메시지를 출력하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_Form
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Form = Aspose::Pdf::Facades::Form;

void InspectFormFields(String inputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);

    for (auto fieldName : form->get_FieldNames())
    {
        std::cout << fieldName << " = " << form->GetField(fieldName) << std::endl;
    }
}
} // namespace Facades::Examples::PDF_Form
```
