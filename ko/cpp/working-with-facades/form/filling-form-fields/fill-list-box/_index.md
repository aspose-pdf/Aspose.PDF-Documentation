---
title: "C++에서 목록 상자 채우기"
linktitle: "목록 상자 채우기"
type: docs
weight: 40
url: /ko/cpp/fill-list-box/
description: "Aspose.PDF의 Form 퍼사드를 사용한 C++에서 목록 상자 채우기"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Form 퍼사드를 사용한 목록 상자 채우기"
Abstract: "favorite_colors를 Red(빨강)로 설정합니다."
---

이 작업에 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)를 사용합니다. 아래 예제는 원본 C++ 코드와 API 참조 단계를 그대로 유지합니다.

## 목록 상자 필드 채우기

favorite_colors를 Red로 설정합니다.

1. [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 연결합니다.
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

void FillListBoxFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->FillField(u"favorite_colors", String(u"Red"));
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
