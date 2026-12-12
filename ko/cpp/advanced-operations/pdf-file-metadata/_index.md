---
title: "C++에서 PDF 파일 메타데이터 사용하기"
linktitle: "PDF 파일 메타데이터"
type: docs
weight: 200
url: /ko/cpp/pdf-file-metadata/
description: "Aspose.PDF for C++를 사용하여 PDF 문서 정보 읽기 및 업데이트하고, XMP 네임스페이스 접두어를 등록한 후 XMP 값을 설정합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 문서 속성 및 XMP 메타데이터 가져오기 및 설정하기"
Abstract: "Aspose.PDF for C++를 사용하여 저자, 제목, 키워드, 날짜 등 PDF 정보 필드를 읽고 업데이트하는 방법을 학습합니다. 이 예제는 또한 XMP 네임스페이스 접두어를 등록하고 XmpValue를 통해 타임스탬프 및 문자열 값을 추가합니다."
---

이 페이지에서는 파일 정보 읽기, XMP 네임스페이스 접두어 등록, 표준 속성 업데이트, XMP 값 추가를 위한 네 가지 제공 예제를 다룹니다.

저자, 제목, 주제, 키워드, 날짜 등 필드에는 [DocumentInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/documentinfo/)를 사용합니다. XMP 속성에는 [Metadata](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/)를 사용하고, C++ 값을 [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/)로 래핑합니다.

프로젝트를 구성하여 Aspose.PDF for C++를 포함하고 링크하며, 입력 PDF를 제공하고 예제를 호출하기 전에 출력 디렉터리를 생성합니다. 스니펫에서는 프로젝트별 pdf-file-metadata.h 헤더 파일 포함 부분을 생략합니다. 읽기 함수는 파일을 저장하지 않고 정보만 인쇄하며, 각 쓰기 함수는 자체 출력 경로를 인수로 받아들입니다.

## PDF 파일 정보 가져오기

표준 문서 정보를 읽어 PDF를 수정하지 않고 값을 인쇄합니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. get_Info()를 통해 [DocumentInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/documentinfo/)에 접근합니다.
1. Author, CreationDate, Keywords, ModDate, Subject, Title을 읽으세요.
1. 값을 콘솔에 인쇄합니다.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocumentInfo.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: GetPdfFileInformation(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto docInfo = document->get_Info();

    std::cout << "Author: " << docInfo->get_Author() << std::endl;
    std::cout << "Creation Date: " << docInfo->get_CreationDate().ToString() << std::endl;
    std::cout << "Keywords: " << docInfo->get_Keywords() << std::endl;
    std::cout << "Modify Date: " << docInfo->get_ModDate().ToString() << std::endl;
    std::cout << "Subject: " << docInfo->get_Subject() << std::endl;
    std::cout << "Title: " << docInfo->get_Title() << std::endl;
}
```

## 네임스페이스 접두어를 사용하여 XMP 메타데이터 설정

Adobe XMP 네임스페이스의 xmp prefix를 등록하고 수정 타임스탬프를 추가합니다.

1. 입력 파일 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [Metadata](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/)에 액세스하여 xmp prefix 및 네임스페이스 URI를 사용하여 [RegisterNamespaceUri()](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/)를 호출하세요.
1. 현재 [DateTimeOffset](https://reference.aspose.com/pdf/cpp/system/datetimeoffset/)를 가져와 편도(o) 형식으로 포맷합니다.
1. 포맷된 타임스탬프를 [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/)로 감싸고, xmp:ModifyDate에 대해 [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/)를 호출합니다.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 업데이트된 PDF를 저장하세요.

```cpp
#include <iostream>
#include <system/date_time_offset.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Metadata.h>
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: SetPrefixMetadata(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Metadata()->RegisterNamespaceUri(u"xmp", u"http://ns.adobe.com/xap/1.0/");
    document->get_Metadata()->Add(u"xmp:ModifyDate", MakeObject<XmpValue>(DateTimeOffset::get_Now().ToString(u"o")));
    document->Save(outputFile);

    std::cout << "Prefix metadata saved to " << outputFile << std::endl;
}
```

## PDF 파일 정보 설정

문서 정보 필드를 업데이트하고 별도의 출력 PDF를 저장합니다.

예제에서는 현재 시간을 CreationDate와 ModDate 모두에 할당하여 기존 생성일자를 덮어씁니다. 원래 날짜를 유지하려면 이러한 할당을 적절히 조정하세요.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 열고 해당 [DocumentInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/documentinfo/)에 접근합니다.
1. [DateTime::get_Now()](https://reference.aspose.com/pdf/cpp/system/datetime/)를 사용하여 현재 시간을 가져오세요.
1. 작성자, 생성일, 키워드, 수정일, 주제 및 제목을 설정하세요.
1. 생성자 및 생산자를 설정하세요.
1. PDF를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하고 출력 경로를 인쇄합니다.

```cpp
#include <iostream>
#include <system/date_time.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocumentInfo.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: SetFileInformation(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto docInfo = document->get_Info();
    auto now = DateTime::get_Now();

    docInfo->set_Author(u"Aspose");
    docInfo->set_CreationDate(now);
    docInfo->set_Keywords(u"Aspose.Pdf, DOM, API");
    docInfo->set_ModDate(now);
    docInfo->set_Subject(u"PDF Information");
    docInfo->set_Title(u"Setting PDF Document Information");
    docInfo->set_Producer(u"Custom producer");
    docInfo->set_Creator(u"Custom creator");
    document->Save(outputFile);

    std::cout << "File information saved to " << outputFile << std::endl;
}
```

## XMP 속성 값을 설정합니다

예제에서 샘플 생성일, 닉네임 및 사용자 정의 속성을 PDF 메타데이터에 추가합니다.

예제에서 제공된 xmp:CustomProperty 이름을 유지합니다. 이를 표준 XMP 속성 대신 샘플 애플리케이션 데이터로 처리합니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 는 get_Metadata()을 통해 [Metadata](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/)에 접근합니다.
1. 는 현재 [DateTimeOffset](https://reference.aspose.com/pdf/cpp/system/datetimeoffset/) 왕복 문자열을 [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/)로 래핑하고 xmp:CreateDate를 추가합니다.
1. 는 [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/) 문자열을 사용하여 xmp:Nickname과 xmp:CustomProperty를 추가하세요.
1. 업데이트된 PDF를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하고 출력 경로를 인쇄합니다.

```cpp
#include <iostream>
#include <system/date_time_offset.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Metadata.h>
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: SetXmpMetadata(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Metadata()->Add(u"xmp:CreateDate", MakeObject<XmpValue>(DateTimeOffset::get_Now().ToString(u"o")));
    document->get_Metadata()->Add(u"xmp:Nickname", MakeObject<XmpValue>(u"Nickname"));
    document->get_Metadata()->Add(u"xmp:CustomProperty", MakeObject<XmpValue>(u"Custom Value"));
    document->Save(outputFile);

    std::cout << "XMP metadata saved to " << outputFile << std::endl;
}
```
