---
title: "C++에서 XML(으)로 내보내기"
linktitle: "XML(으)로 내보내기"
type: docs
weight: 40
url: /ko/cpp/export-to-xml/
description: "C++에서 Aspose.PDF의 Form 퍼사드를 사용하여 XML(으)로 내보내기."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Form 퍼사드를 사용하여 XML(으)로 내보내기"
Abstract: "바인딩된 폼 데이터를 XML 출력 스트림으로 내보냅니다."
---

이 작업에 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)을(를) 사용합니다. 아래 예제는 원래의 C++ 코드 및 API 참조 단계를 그대로 유지합니다.

## XML 내보내기

바인딩된 폼 데이터를 XML 출력 스트림으로 내보냅니다.

1. [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 바인딩합니다.
1. XML 데이터를 [Form::ExportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/exportxml/)로 기록합니다.
1. 내보낸 데이터 파일로 출력 스트림을 사용하세요.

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

void ExportXml(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    auto outputStream = System::IO::File::Create(outputFile);

    form->Facade::BindPdf(inputFile);
    form->ExportXml(outputStream);
}
} // namespace Facades::Examples::PDF_Form
```
