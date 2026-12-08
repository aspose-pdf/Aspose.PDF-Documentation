---
title: "C++에서 PDF 양식 데이터를 가져오고 내보내기"
linktitle: "양식 데이터 가져오기 및 내보내기"
type: docs
weight: 40
url: /ko/cpp/import-export-form-data/
description: "Aspose.PDF for C++를 사용하여 FDF, XFDF 및 XML 형식으로 PDF 양식 데이터를 내보내고 가져오기"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 FDF, XFDF 및 XML를 통해 AcroForm 데이터 교환"
Abstract: "Aspose.PDF for C++을 사용하여 PDF와 외부 데이터 파일 간에 필드 데이터를 이동하는 방법을 알아보세요. 이 예제는 세 가지 형식을 내보내고, 업데이트된 PDF를 저장하기 전에 해당 데이터 파일을 가져옵니다."
---

## 양식 데이터를 FDF로 내보내기

1. 입력용 PDF에 대한 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)Facade 생성
1. 쓰기 가능한 출력 스트림을 생성하세요.
1. 스트림을 사용하여 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)에서 [ExportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)를 호출하세요.
1. 스트림과 페이스드를 닫으세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>

using namespace System;

void ExportDataToFdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::Create(outputFile);
    form->ExportFdf(stream);
    stream->Close();
    form->Close();
}
```

## XFDF로 양식 데이터를 내보냅니다

1. 입력 PDF에 대한 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 페이스드를 생성하세요.
1. 쓰기 가능한 출력 스트림을 생성하세요.
1. 스트림을 사용하여 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)에서 [ExportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)를 호출하세요.
1. 스트림과 페이스드를 닫으세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExportDataToXfdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::Create(outputFile);
    form->ExportXfdf(stream);
    stream->Close();
    form->Close();
}
```

## XML로 폼 데이터 내보내기

1. 입력 PDF에 대한 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 페이스드 생성하기.
1. 쓰기 가능한 출력 스트림 생성하기.
1. [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)에서 [ExportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)로 스트림을 사용하여 호출하세요.
1. 스트림과 페이스를 닫으세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExportDataToXml(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::Create(outputFile);
    form->ExportXml(stream);
    stream->Close();
    form->Close();
}
```

## FDF에서 양식 데이터를 가져옵니다

데이터 파일은 inputFile이 아니라 outputFile에 상대적인 경로로 해결됩니다.

1. 입력 PDF에 대한 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 페이스를 생성하세요.
1. 출력 PDF 디렉터리에서 StudentInfoFormElectronic.fdf를 여세요.
1. [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)에서 스트림을 사용하여 [ImportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)를 호출하세요.
1. 수정된 PDF을 outputFile에 저장하세요.
1. 입력 스트림과 페이스드를 닫으세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ImportDataFromFdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::OpenRead(System::IO::Path::Combine(
        System::IO::Path::GetDirectoryName(outputFile), u"StudentInfoFormElectronic.fdf"));
    form->ImportFdf(stream);
    form->Save(outputFile);
    stream->Close();
    form->Close();
}
```

## XFDF에서 폼 데이터를 가져옵니다

데이터 파일은 inputFile이 아닌 outputFile을 기준으로 상대 경로로 해석됩니다.

1. 입력 PDF에 대한 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 페이스드를 생성하세요.
1. output PDF 디렉터리에서 StudentInfoFormElectronic.xfdf를 여세요.
1. 스트림을 사용하여 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)에 [ImportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)를 호출하세요.
1. 수정된 PDF을 outputFile에 저장하세요.
1. 입력 스트림과 페이ç를 닫으세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ImportDataFromXfdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::OpenRead(System::IO::Path::Combine(
        System::IO::Path::GetDirectoryName(outputFile), u"StudentInfoFormElectronic.xfdf"));
    form->ImportXfdf(stream);
    form->Save(outputFile);
    stream->Close();
    form->Close();
}
```

## XML에서 폼 데이터를 가져옵니다

XML 예제는 성공 후 또는 System::Exception이 캐치될 때 스트림과 페이ç를 닫은 후 예외를 다시 발생시킵니다.

1. 입력 PDF에 대한 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 파사드를 생성하세요.
1. 출력 PDF 디렉터리에서 StudentInfoFormElectronic.xml를 여세요.
1. 스트림과 함께 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)에서 [ImportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)를 호출하세요.
1. 수정된 PDF을 outputFile에 저장하세요.
1. 입력 스트림과 파사드를 닫으세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ImportDataFromXml(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::OpenRead(System::IO::Path::Combine(
        System::IO::Path::GetDirectoryName(outputFile), u"StudentInfoFormElectronic.xml"));

    const auto cleanup = [&]() {
        stream->Close();
        form->Close();
    };

    try {
        form->ImportXml(stream);
        form->Save(outputFile);
    }
    catch (const System::Exception&) {
        cleanup();
        throw;
    }

    cleanup();
}
```
