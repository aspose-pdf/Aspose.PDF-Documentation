---
title: "C++에서 XFA 양식을 AcroForms로 변환"
linktitle: "XFA 양식"
type: docs
weight: 80
url: /ko/cpp/xfa-forms/
description: "XFA 양식을 표준 AcroForm로 변환하고, 선택적으로 Aspose.PDF for C++를 사용하여 NeedsRendering 플래그를 무시합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 XFA 양식 유형을 표준 AcroForm로 변경"
Abstract: "PDF 양식 유형을 표준 Aspose.PDF for C++로 설정하는 방법을 알아보세요. 두 번째 예제에서는 IgnoreNeedsRendering를 활성화하고 변환된 문서를 저장하기 전에 XFA 렌더링 플래그를 확인합니다."
---

## 동적 XFA 양식 변환

1. 입력 PDF을 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/)를 가져와서 그 유형을 [FormType](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/formtype/)::Standard로 설정하세요.
1. PDF를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)와 함께 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/FormType.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;

void ConvertDynamicXfaToAcroform(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Form()->set_Type(FormType::Standard);
    document->Save(outputFile);
}
```

## XFA 렌더링 플래그 확인을 통해 변환 수행

입력 내용에 대한 변환된 필드 및 외관을 검토하세요. 특히 렌더링 요구 사항을 무시하는 경우에 더욱 주의하세요.

1. 입력된 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/)를 가져와서 null이 아닌지 확인하세요.
1. HasXfa 및 NeedsRendering이 모두 true인 경우, IgnoreNeedsRendering을 true로 설정합니다.
1. 유형을 [FormType](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/formtype/)::Standard로 설정하세요.
1. PDF를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/FormType.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

void ConvertXfaFormWithIgnoreNeedsRendering(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto form = document->get_Form();

    if (form != nullptr)
    {
        if (form->get_HasXfa() && form->get_NeedsRendering())
        {
            form->set_IgnoreNeedsRendering(true);
        }
        form->set_Type(FormType::Standard);
    }

    document->Save(outputFile);
}
```
