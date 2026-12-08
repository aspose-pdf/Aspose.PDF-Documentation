---
title: "C++에서 모든 필드를 평평하게 평면화하기"
linktitle: "모든 필드를 평평하게 평면화하기"
type: docs
weight: 10
url: /ko/cpp/flatten-all-fields/
description: "C++에서 Aspose.PDF의 폼 파사드를 사용하여 모든 필드를 평평하게 평면화하기."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "폼 파사드를 사용하여 모든 필드를 평평하게 평면화하기"
Abstract: "PDF를 저장하기 전에 모든 폼 필드를 페이지 콘텐츠로 평면화하기."
---

이 작업에는 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)를 사용합니다. 아래 예제는 원래의 C++ 코드 및 API 참조 단계를 그대로 유지합니다.

## 모든 필드를 평평하게 평면화하기

모든 폼 필드를 PDF 저장 전에 페이지 콘텐츠로 평탄화합니다.

1. [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)에 바인딩합니다.
1. 필드를 [Form::FlattenAllFields()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/flattenallfields/)로 평탄화합니다.
1. 결과 PDF를 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)::`Save()`와 함께 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Form
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Form = Aspose::Pdf::Facades::Form;

void FlattenAllFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->FlattenAllFields();
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
