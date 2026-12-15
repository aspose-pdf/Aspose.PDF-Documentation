---
title: |-
  , C++에서 XFDF로 내보내기
linktitle: |-
  , XFDF로 내보내기
type: docs
weight: 20
url: /ko/cpp/export-to-xfdf/
description: |-
  , Aspose.PDF의 Form facade를 사용하여 C++에서 XFDF로 내보내기
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: |-
  , Form Facade를 사용하여 XFDF로 내보내기
Abstract: |-
  , 바인딩된 폼 데이터를 XFDF 출력 스트림으로 내보내기
---

, 이 작업에 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)를 사용합니다. 아래 예제는 원래 C++ 코드 및 API 참조 단계를 유지합니다.

## , XFDF로 내보내기

바운드 폼 데이터를 XFDF 출력 스트림으로 내보냅니다.

1. [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)에 바인딩합니다.
1. XFDF 데이터를 [Form::ExportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/exportxfdf/)로 기록합니다.
1. 내보내진 데이터 파일로 출력 스트림을 사용하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Form
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Form = Aspose::Pdf::Facades::Form;

void ExportXfdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    auto outputStream = System::IO::File::Create(outputFile);

    form->Facade::BindPdf(inputFile);
    form->ExportXfdf(outputStream);
}
} // namespace Facades::Examples::PDF_Form
```
