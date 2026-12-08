---
title: "C++를 사용하여 PDF 양식 필드 채우기"
linktitle: "AcroForm 양식 채우기"
type: docs
weight: 20
url: /ko/cpp/fill-form/
description: "Aspose.PDF for C++를 사용하여 기존 PDF 양식의 선택된 명명된 필드 채우기."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++를 사용하여 명명된 AcroForm 필드 채우기"
Abstract: "Aspose.PDF for C++의 Form 파사드에서 기존 필드 이름을 찾고 값을 할당하는 방법을 설명합니다. 예제에서는 선택한 네 개의 필드에 값을 입력하고 변경한 PDF를 저장합니다."
---

## 선택된 명명된 필드 채우기

일치하는 필드 이름만 채워집니다. 샘플은 FillField()의 부울 결과를 검사하지 않습니다.

1. 입력 PDF에 대한 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 파사드를 생성하세요.
1. 제공된 이름과 값인 성, 이름, 도시 및 국가를 준비합니다.
1. FieldNames를 반복하면서 네 개의 대상 이름과 일치시킵니다.
1. [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)의 일치하는 필드에 대해 [FillField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)를 호출하세요.
1. 페이스드를 outputFile에 저장하고 닫으세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void FillForm(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    const String names[] = {u"First Name", u"Last Name", u"City", u"Country"};
    const String values[] = {u"Alexander_New", u"Greenfield_New", u"Yellowtown_New", u"Redland_New"};
    for (const auto &fieldName : form->get_FieldNames())
        for (int i = 0; i < 4; ++i)
            if (fieldName == names[i])
                form->FillField(fieldName, values[i]);
    form->Save(outputFile);
    form->Close();
}
```
