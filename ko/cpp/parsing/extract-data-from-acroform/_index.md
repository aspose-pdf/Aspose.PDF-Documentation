---
title: "AcroForm 데이터를 C++로 추출"
linktitle: "AcroForm에서 데이터 추출"
type: docs
weight: 50
url: /ko/cpp/extract-data-from-acroform/
description: "PDF 양식 필드를 읽고 XML, FDF, XFDF 또는 Aspose.PDF for C++를 사용해 JSON 스타일 파일로 값 내보내기"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++로 PDF 양식 필드 값을 읽고 내보내기"
Abstract: "Aspose.PDF for C++를 사용해 AcroForm 필드 이름과 값을 읽는 방법 배우기. 예제에서는 양식 데이터를 XML, FDF 및 XFDF로 내보내고 필드 값을 JSON 스타일 파일에 씁니다."
---

PDF 양식 필드를 읽고 XML, FDF, XFDF 또는 Aspose.PDF for C++를 사용해 JSON 스타일 파일로 값 내보내기

## 필드 이름과 값 읽기

각 양식 필드의 부분 이름과 값을 인쇄합니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 문서 양식 필드를 가져오세요.
1. 필드를 반복하면서 PartialName과 Value를 읽으세요.
1. 각 이름과 값을 인쇄합니다.

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFormFields(System::String inputFile)
{
    // Open document
    auto document = MakeObject<Document>(inputFile);

    // Get values from all fields
    for (auto& formField : document->get_Form()->get_Fields()) {
        System::Console::WriteLine(u"Field Name : {0}", formField->get_PartialName());
        System::Console::WriteLine(u"Value : {0}", formField->get_Value());
    }
}
```

## 양식 데이터를 XML로 내보냅니다

양식 데이터를 XML 출력 스트림에 작성합니다.

1. 입력 파일에서 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) facade를 생성하세요.
1. 쓰기 가능한 출력 스트림을 여세요.
1. 스트림으로 [ExportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)를 호출하세요.
1. 출력 스트림을 닫으세요.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Facades/Form.h>

void ExtractFormFieldsToXML(System::String inputFile, System::String outputFile)
{

    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto fdfOutputStream = System::IO::File::OpenWrite(outputFile);

    // Export data
    form->ExportXml(fdfOutputStream);

    // Close file stream
    fdfOutputStream->Close();
}
```

## 양식 데이터를 FDF(으)로 내보내기

양식 데이터를 FDF 출력 스트림에 기록합니다.

1. 입력 파일에서 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 파사드를 생성하세요.
1. 쓰기 가능한 출력 스트림을 여세요.
1. 스트림으로 [ExportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)를 호출하세요.
1. 출력 스트림을 닫으세요.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Facades/Form.h>

void ExtractFormExportFDF(System::String inputFile, System::String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);

    auto fdfOutputStream = System::IO::File::OpenWrite(outputFile);

    // Export data
    form->ExportFdf(fdfOutputStream);

    // Close file stream
    fdfOutputStream->Close();
}
```

## 양식 데이터를 XFDF(으)로 내보내기

양식 데이터를 XFDF 출력 스트림에 기록합니다.

1. 입력 파일에서 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 페이스드를 생성하세요.
1. 쓰기 가능한 출력 스트림을 여세요.
1. 스트림을 사용하여 [ExportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)를 호출하세요.
1. 출력 스트림을 닫으세요.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Facades/Form.h>

void ExtractFormExportXFDF(System::String inputFile, System::String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);

    auto fdfOutputStream = System::IO::File::OpenWrite(outputFile);

    // Export data
    form->ExportXfdf(fdfOutputStream);

    // Close file stream
    fdfOutputStream->Close();
}
```

## 필드 값을 JSON 스타일 파일로 내보냅니다

필드 이름을 값에 매핑하는 객체를 구축하여 입력 PDF 옆에 기록합니다.

도우미는 역슬래시 및 따옴표만 이스케이프합니다. 줄바꿈과 같은 제어 문자를 포함하는 값은 추가적인 JSON 이스케이프가 필요합니다. 예제는 파생된 JSON 출력 경로를 덮어씁니다.

1. 입력 파일에서 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 파사드를 생성하세요.
1. 필드 이름을 읽고 [GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)를 사용하여 각 값을 검색합니다.
1. 제공된 헬퍼를 사용하여 역슬래시와 따옴표를 이스케이프 처리합니다.
1. StringBuilder을 사용하여 객체 텍스트를 빌드합니다.
1. 텍스트를 inputFile + .json 파일로 저장하세요.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/Form.h>

using namespace System;
using namespace Aspose::Pdf::Facades;

static String escapeJson(String value) {
    if (value == nullptr) {
        return String::Empty;
    }
    return value
        .Replace(u"\\", u"\\\\")
        .Replace(u"\"", u"\\\"");
}

void ExtractFormFieldsToJSON(System::String inputFile)
{
    auto form = MakeObject<Form>(inputFile);

    auto json = MakeObject<System::Text::StringBuilder>();
    json->Append(u"{\n");
    auto fieldNames = form->get_FieldNames();
    for (int i = 0; i < fieldNames->get_Length(); i++) {
        String fieldName = fieldNames[i];
        json->Append(u"    \"")
            ->Append(escapeJson(fieldName))
            ->Append(u"\": \"")
            ->Append(escapeJson(form->GetField(fieldName)))
            ->Append(u"\"");
        if (i < fieldNames->get_Length() - 1) {
            json->Append(u",");
        }
        json->Append(u"\n");
    }
    json->Append(u"}\n");
    System::IO::File::WriteAllText(inputFile + u".json", json->ToString());
}
```
