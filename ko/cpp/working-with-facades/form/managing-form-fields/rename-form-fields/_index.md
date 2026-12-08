---
title: "C++에서 폼 필드 이름 변경"
linktitle: "폼 필드 이름 변경"
type: docs
weight: 30
url: /ko/cpp/rename-form-fields/
description: "Aspose.PDF의 폼 패사드를 사용하여 C++에서 폼 필드 이름 변경"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "폼 패사드를 사용한 폼 필드 이름 변경"
Abstract: "'First Name'과 'Last Name'을 각각 'NewFirstName'과 'NewLastName'으로 변경."
---

이 작업에는 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)를 사용합니다. 아래 예제는 기존 C++ 코드 및 API 참조 단계를 그대로 유지합니다.

## 폼 필드 이름 변경

첫 이름과 성을 NewFirstName 및 NewLastName으로 이름 변경.

1. [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 생성.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)에 바인딩.
1. [Form::RenameField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/renamefield/)로 필드 이름 변경.
1. 결과 PDF를 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)::`Save()`로 저장.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Form
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Form = Aspose::Pdf::Facades::Form;

void RenameFormFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->RenameField(u"First Name", u"NewFirstName");
    form->RenameField(u"Last Name", u"NewLastName");
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
