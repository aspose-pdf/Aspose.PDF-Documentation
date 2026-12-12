---
title: "C++에서 PDF XMP 메타데이터 관리"
linktitle: "PdfXmpMetadata 클래스"
type: docs
weight: 130
url: /ko/cpp/pdfxmpmetadata-class/
description: "Aspose.PDF for C++를 사용하여 XMP 속성 추가, 업데이트, 제거 및 읽기, 그리고 사용자 정의 메타데이터 네임스페이스 등록"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF XMP 속성 읽기 및 사용자 정의"
Abstract: "PdfXmpMetadata를 사용하여 표준 및 사용자 정의 XMP 속성 작성 및 네임스페이스 등록. 이와 관련된 예제에서는 예상되는 속성을 읽고 텍스트 보고서를 작성합니다."
---

[PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/)를 사용하여 XMP 속성 추가, 업데이트, 제거 및 읽기, 그리고 사용자 정의 메타데이터 네임스페이스 등록.

읽기 예제는 AddXmpMetadata가 작성한 표준 및 사용자 정의 키를 예상합니다. outputFile은 수정된 PDF가 아닌 텍스트 보고서입니다.

이 스니펫들은 SDK 포함 및 예제 네임스페이스가 포함된 독립적인 예제 함수입니다. Aspose.PDF for C++ SDK를 구성하고, 샘플에서 참조하는 입력 리소스를 제공한 후, 쓰기 가능한 출력 경로를 선택하세요. 예제는 소스 필드 이름, 페이지 인덱스, 좌표 및 옵션을 그대로 유지합니다.

## PdfXmpMetadata 워크플로우

- [XMP 메타데이터 추가](#add-xmp-metadata)
- [XMP 메타데이터 가져오기](#get-xmp-metadata)

## XMP 메타데이터 추가 {#add-xmp-metadata}

표준 타임스탬프 및 작성 도구 설정, ModifyDate 제거, 그리고 사용자 정의 속성 등록 및 업데이트.

1. [PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/) 생성.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)에 바인딩합니다.
1. [PdfXmpMetadata::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/add/)를 사용하여 XMP 속성을 추가하세요.
1. [PdfXmpMetadata::Remove()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/remove/)를 사용하여 XMP 속성을 제거하세요.
1. [PdfXmpMetadata::RegisterNamespaceURI()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/registernamespaceuri/)를 사용하여 사용자 지정 네임스페이스를 등록합니다.
1. 메타데이터 값을 [PdfXmpMetadata::idx_set()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/idx_set/)(으)로 업데이트합니다.
1. 결과 PDF를 [PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/)::`Save()`(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>
#include <Aspose.PDF.Cpp/Facades/DefaultMetadataProperties.h>
#include <Aspose.PDF.Cpp/Facades/PdfXmpMetadata.h>
#include <system/date_time_offset.h>
#include <system/string.h>

namespace Facades::Examples::PDF_XmpMetaData
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void AddXmpMetadata(String inputFile, String outputFile)
	{
		auto xmp = MakeObject<PdfXmpMetadata>();
		xmp->BindPdf(inputFile);
		auto timestamp = MakeObject<XmpValue>(DateTimeOffset::get_UtcNow().ToString(u"o"));
		xmp->Add(DefaultMetadataProperties::CreateDate, timestamp);
		xmp->Add(DefaultMetadataProperties::MetadataDate, timestamp);
		xmp->Add(DefaultMetadataProperties::CreatorTool, MakeObject<XmpValue>(u"Creator tool name"));
		xmp->Remove(DefaultMetadataProperties::ModifyDate);
		xmp->RegisterNamespaceURI(u"customNamespace", u"http://www.customNameSpaces.com/ns/");
		xmp->Add(u"customNamespace:UserPropertyName", MakeObject<XmpValue>(u"UserPropertyValue"));
		xmp->idx_set(u"customNamespace:UserPropertyName", MakeObject<XmpValue>(u"UserPropertyValue2"));
		xmp->Save(outputFile);
	}
} // namespace Facades::Examples::PDF_XmpMetaData
```

## XMP 메타데이터 가져오기 {#get-xmp-metadata}

예상 표준 및 사용자 정의 XMP 키를 읽고, 이를 출력하며, 텍스트 보고서를 작성합니다.

1. [PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/) 생성하기.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)(으)에 바인딩합니다.
1. 메타데이터 값을 [PdfXmpMetadata::idx_get()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/idx_get/)(으)로 읽으세요.
1. 수집된 값을 출력 텍스트 파일에 기록합니다.

```cpp
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>
#include <Aspose.PDF.Cpp/Facades/DefaultMetadataProperties.h>
#include <Aspose.PDF.Cpp/Facades/PdfXmpMetadata.h>
#include <iostream>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_XmpMetaData
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetXmpMetadata(String inputFile, String outputFile)
{
    auto xmp = MakeObject<PdfXmpMetadata>();
    xmp->BindPdf(inputFile);
    String report;
    for (auto key : {DefaultMetadataProperties::CreateDate, DefaultMetadataProperties::MetadataDate,
                     DefaultMetadataProperties::CreatorTool})
        report += xmp->idx_get(key)->ToString() + u"\n";
    report += xmp->idx_get(u"customNamespace:UserPropertyName")->ToString() + u"\n";
    std::cout << report << std::endl;
    System::IO::File::WriteAllText(outputFile, report);
}
} // namespace Facades::Examples::PDF_XmpMetaData
```
