---
title: "C++에서 라디오 버튼 필드 채우기"
linktitle: "라디오 버튼 필드 채우기"
type: docs
weight: 30
url: /ko/cpp/fill-radio-button-fields/
description: "C++에서 라디오 버튼 필드 채우기 — Aspose.PDF의 폼 파사드 사용"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "폼 파사드를 사용하여 라디오 버튼 필드 채우기"
Abstract: "성별 필드에서 0번 옵션 선택하기"
---

이 작업에는 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)를 사용하세요. 아래 예제는 원래의 C++ 코드와 API 참조 단계를 유지합니다.

## 라디오 버튼 필드 채우기

성별 필드에서 옵션 인덱스 0을 선택합니다.

1. [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)를 생성하세요.
1. PDF 입력값을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 바인딩합니다.
1. [Form::FillField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/fillfield/)로 명명된 필드를 채웁니다.
1. 결과 PDF를 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)::`Save()`로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Form
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Form = Aspose::Pdf::Facades::Form;

void FillRadioButtonFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->FillField(u"gender", 0);
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
