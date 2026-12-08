---
title: "C++에서 단일행 필드를 다중행 필드로 변경"
linktitle: "단일행 필드를 다중행 필드로 변경"
type: docs
weight: 80
url: /ko/cpp/single-to-multiple/
description: "Aspose.PDF 내의 FormEditor 페이스드를 사용한 C++에서 단일행 필드를 다중행 필드로 변경"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "FormEditor 페이스드를 사용한 단일행 필드에서 다중행 필드로 변경"
Abstract: "도시 필드를 단일행 필드에서 다중행 필드로 변환"
---

이 작업에 [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)을(를) 사용합니다. 아래 예제는 원래의 C++ 코드와 API 참조 단계를 그대로 유지합니다.

## 단일행에서 다중행으로

도시 필드를 단일 줄 필드에서 다중 줄 필드로 변환합니다.

1. [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 연결합니다.
1. [FormEditor::Single2Multiple()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/single2multiple/)로 다중 줄 입력을 활성화합니다.
1. 결과 PDF를 [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/)와 함께 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SingleToMultiple(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->Single2Multiple(u"City");
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
