---
title: |-
  , C++로 FDF(으)로 내보내기
linktitle: |-
  , FDF(으)로 내보내기
type: docs
weight: 10
url: /ko/cpp/export-to-fdf/
description: |-
  , C++로 FDF(으)로 내보내기 및 Aspose.PDF의 폼 파사드 사용
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: |-
  , 폼 파사드를 사용하여 FDF(으)로 내보내기
Abstract: |-
  , 바인딩된 폼 데이터를 FDF 출력 스트림으로 내보내기
---

, 이 작업에 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 사용. 아래 예제는 원래의 C++ 코드 및 API 참조 단계를 유지합니다.

## , FDF 내보내기

바인딩된 양식 데이터를 FDF 출력 스트림으로 내보냅니다.

1. [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 바인딩합니다.
1. FDF 데이터를 [Form::ExportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/exportfdf/)를 사용하여 기록합니다.
1. 출력 스트림을 내보낸 데이터 파일로 사용하세요.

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

void ExportFdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    auto outputStream = System::IO::File::Create(outputFile);

    form->Facade::BindPdf(inputFile);
    form->ExportFdf(outputStream);
}
} // namespace Facades::Examples::PDF_Form
```
