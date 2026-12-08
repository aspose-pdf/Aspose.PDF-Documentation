---
title: "PDF form 데이터를 C++로 추출"
linktitle: "AcroForm 추출"
type: docs
weight: 30
url: /ko/cpp/extract-form/
description: "PDF 폼 필드 값을 읽고 Aspose.PDF for C++를 사용하여 name-to-value JSON 객체로 내보내기"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "AcroForm 값을 읽고 C++로 필드 데이터를 JSON으로 내보내기"
Abstract: "Form 패사드를 통해 필드 이름을 열거하고 Aspose.PDF for C++에서 값을 검색하는 방법을 알아보세요. JSON 예제는 문자열을 이스케이프 처리하며, 두 번째 진입점은 동일한 구현에 위임합니다."
---

PDF 폼 필드 값을 읽고 Aspose.PDF for C++를 사용하여 name-to-value JSON 객체로 내보내기

## 필드 이름과 값 인쇄

outputFile 매개변수는 사용되지 않으며, 결과는 콘솔에 출력됩니다.

1. 입력PDF에 대한 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 퍼사드를 생성하세요.
1. FieldNames를 반복 처리합니다.
1. 각 이름에 대해 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)에서 [GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)를 호출하고 값을 출력하세요.
1. 필드 수를 출력하고 퍼사드를 닫으세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void GetValuesFromAllFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    for (const auto &name : form->get_FieldNames())
        std::cout << name << ": " << form->GetField(name) << std::endl;

    std::cout << "Fields: " << form->get_FieldNames()->get_Length() << std::endl;
    form->Close();
}
```

## 필드 값을 JSON으로 내보냅니다

이 기능은 필드 정의 전체, 위젯 기하학적 정보 또는 외형 설정이 아닌 이름과 값을 내보냅니다.

1. 입력PDF에 대한 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 퍼사드를 생성하세요.
1. 따옴표, 역슬래시 및 제어 문자를 이스케이프하는 헬퍼를 정의합니다.
1. FieldNames를 순회하며 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)에서 [GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)를 사용하여 각 값을 검색합니다.
1. 속성이 필드 이름을 문자열 값에 매핑되는 JSON 객체를 생성하세요.
1. JSON 텍스트를 outputFile에 기록하고 패사드를 닫으세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFormFieldsToJson(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto escape = [](const String &value) {
        String result;
        for (int i = 0; i < value.get_Length(); ++i)
        {
            char16_t c = value[i];
            if (c == u'"' || c == u'\\')
            {
                result += u'\\';
                result += c;
            }
            else if (c < 0x20)
                result += String::Format(u"\\u{0:x4}", static_cast<int>(c));
            else
                result += c;
        }
        return result;
    };
    String json = u"{\n";
    auto names = form->get_FieldNames();
    for (int i = 0; i < names->get_Length(); ++i)
    {
        auto name = names->idx_get(i);
        json += u"    \"" + escape(name) + u"\": \"" + escape(form->GetField(name)) + u"\"";
        if (i + 1 < names->get_Length())
            json += u",";
        json += u"\n";
    }
    json += u"}\n";
    System::IO::File::WriteAllText(outputFile, json);
    form->Close();
}
```

## 위임 기반 JSON 진입점을 사용합니다

Doc 접미사는 있지만, 이 래퍼는 별도의 문서 기반 JSON 직렬화 API를 사용하지 않습니다.

1. ExtractFormFieldsToJson()의 선언 및 구현을 유지합니다.
1. 입력 PDF 및 출력 JSON 경로를 사용하여 ExtractFormFieldsToJsonDoc()을 호출하세요.
1. 이를 이전 JSON 내보내기 프로그램에 위임합니다.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFormFieldsToJsonDoc(String inputFile, String outputFile)
{
    ExtractFormFieldsToJson(inputFile, outputFile);
}
```
