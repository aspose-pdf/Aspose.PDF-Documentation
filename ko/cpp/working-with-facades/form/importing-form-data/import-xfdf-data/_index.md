---
title: "C++에서 XFDF 데이터 가져오기"
linktitle: "XFDF 데이터 가져오기"
type: docs
weight: 20
url: /ko/cpp/import-xfdf-data/
description: "Aspose.PDF의 Form 페이스드를 사용하여 C++에서 XFDF 데이터 가져오기"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Form 페이스드를 사용하여 XFDF 데이터 가져오기"
Abstract: "데이터 파일에서 XFDF 데이터를 읽어 바운드 폼으로 가져오기"
---

이 작업에 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)를 사용합니다. 아래 예제는 원래 C++ 코드 및 API 참조 단계를 그대로 유지합니다.

## XFDF 가져오기

dataFile에서 XFDF 데이터를 읽어 바인딩된 폼에 가져옵니다.

1. [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 바인딩합니다.
1. [Form::ImportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/importxfdf/)를 사용하여 XFDF 데이터를 가져오세요.
1. 결과 PDF를 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)::`Save()`로 저장하세요.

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

void ImportXfdf(String inputFile, String dataFile, String outputFile)
{
    auto form = MakeObject<Form>();
    auto inputStream = System::IO::File::OpenRead(dataFile);

    form->Facade::BindPdf(inputFile);
    form->ImportXfdf(inputStream);
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
