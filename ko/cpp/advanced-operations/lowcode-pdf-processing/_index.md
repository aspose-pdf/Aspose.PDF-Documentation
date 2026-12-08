---
title: "C++에서 로우코드를 사용해 PDF 처리하기"
linktitle: "로우코어 PDF 처리"
type: docs
weight: 220
url: /ko/cpp/lowcode-pdf-processing/
description: "PDF 변환, 병합, 선형화, 암호화 및 서명, 텍스트 추출, 양식 필드 평탄화, 테이블 추가를 C++ 로우코어 API로 수행합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++ 로우코어 API를 사용한 PDF 변환 및 처리"
Abstract: "파일 입력 및 출력 설정 방법과 Aspose.PDF for C++ 로우코어 프로세서를 활용한 PDF 작업 실행 방법을 학습합니다. 예제는 DOCX 변환, 텍스트 추출, 양식 평탄화, 선형화, 암호화, 서명, 테이블 생성 및 병합을 다룹니다."
---

[Aspose::Pdf::LowCode](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/) 네임스페이스는 일반적인 PDF 작업을 위한 프로세서를 제공합니다. 프로세서와 해당 옵션을 생성하고, [FileDataSource](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/filedatasource/)를 통해 입력 및 출력 경로를 등록한 후 `Process()`를 호출합니다. 텍스트 추출 결과는 [ResultContainer](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/resultcontainer/)를 통해 반환됩니다.

Aspose.PDF for C++에 맞게 구성된 프로젝트에 관련 소스 코드를 추가하고, 라이선스를 적용한 후 파일 경로를 사용하여 예제 함수를 호출합니다. 서로 다른 입력 및 출력 경로를 사용하고, 파일을 기록하는 예제를 실행하기 전에 출력 디렉터리를 생성합니다.

## PDF를 DOCX로 변환하기

DOCX 출력 형식을 사용하여 PDF를 워드 문서로 변환하기.

1. [DocConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/docconverter/) 및 [PdfToDocOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/pdftodocoptions/) 생성하기.
2. 저장 형식을 `SaveFormat::DocX`로 설정하기.
3. 입력 PDF 경로 및 출력 `.docx` 경로를 추가한 후 `Process()`를 호출하기.

```cpp
#include <Aspose.PDF.Cpp/LowCode/DocConverter/DocConverter.h>
#include <Aspose.PDF.Cpp/LowCode/DocConverter/PdfToDocOptions.h>
#include <Aspose.PDF.Cpp/SaveFormat.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void ConvertPdfToDocx(String inputFile, String outputFile)
    {
        auto processor = MakeObject<DocConverter>();
        auto options = MakeObject<PdfToDocOptions>();
        options->set_SaveFormat(SaveFormat::DocX);
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

## PDF에서 텍스트 추출하기

PDF에서 텍스트를 읽어 각 결과를 콘솔에 인쇄하기.

1. [TextExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/textextractor/) 및 [TextExtractorOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/textextractoroptions/) 생성하기.
2. 입력 PDF 경로를 추가하고 `Process()`를 호출하세요.
3. 결과 컬렉션을 반복하며 각 결과를 `ToString()`를 사용하여 인쇄합니다.

```cpp
#include <Aspose.PDF.Cpp/LowCode/TextExtractor/TextExtractor.h>
#include <Aspose.PDF.Cpp/LowCode/TextExtractor/TextExtractorOptions.h>
#include <Aspose.PDF.Cpp/LowCode/ResultContainer.h>
#include <Aspose.PDF.Cpp/LowCode/IOperationResult.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>
#include <system/console.h>
#include <system/collections/list.h>
namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void ExtractPdfText(String inputFile)
    {
        auto processor = MakeObject<TextExtractor>();
        auto options = MakeObject<TextExtractorOptions>();
        options->AddInput(MakeObject<FileDataSource>(inputFile));

        // Text extraction returns text through the result collection.
        auto results = processor->Process(options);
        for (const auto& result : results->get_ResultCollection())
        {
            Console::WriteLine(result->ToString());
        }
    }
}
```

## 모든 PDF 폼 필드를 평면화합니다

PDF 양식의 모든 필드를 평평하게 풀어, 표시되는 모양이 페이지 콘텐츠의 일부가 되도록 합니다.

1. [FormFlattener](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/formflattener/) 및 [FormFlattenAllFieldsOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/formflattenallfieldsoptions/)를 생성하세요.
2. 작성된 PDF 양식과 출력 결과인 PDF 경로를 추가하세요.
3. 평평하게 풀린 양식을 저장하기 위해 `Process()`를 호출하세요.

```cpp
#include <Aspose.PDF.Cpp/LowCode/FormFlattener/FormFlattener.h>
#include <Aspose.PDF.Cpp/LowCode/FormFlattener/FormFlattenAllFieldsOptions.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void FlattenFormFields(String inputFile, String outputFile)
    {
        auto processor = MakeObject<FormFlattener>();
        // Use a PDF containing filled form fields as input.
        auto options = MakeObject<FormFlattenAllFieldsOptions>();
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

## PDF를 선형화합니다

선형화된 복사본을 저장하여 PDF를 점진적 로딩에 대비합니다.

1. [Optimizer](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/optimizer/) 및 [OptimizeOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/optimizeoptions/)를 생성하세요.
2. 입력 및 출력 PDF 경로를 추가하세요.
3. `Process()`를 호출하여 선형화된 PDF를 작성합니다.

```cpp
#include <Aspose.PDF.Cpp/LowCode/Optimizer/Optimizer.h>
#include <Aspose.PDF.Cpp/LowCode/Optimizer/OptimizeOptions.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void OptimizePdf(String inputFile, String outputFile)
    {
        auto processor = MakeObject<Optimizer>();
        // OptimizeOptions requests document linearization.
        auto options = MakeObject<OptimizeOptions>();
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

## PDF를 AES-256으로 암호화합니다

소유자 및 사용자 비밀번호로 PDF를 보호하고, ForbidAll 프리셋을 사용하여 사용자 권한을 제한합니다.

1. [Security](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/security/) 프로세서를 생성하세요.
2. 소유자 및 사용자 비밀번호, ForbidAll 권한 프리셋, AES-256 알고리즘을 사용하여 [EncryptionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/encryptionoptions/)를 생성하세요.
3. 입력 및 출력 PDF 경로를 추가한 후 `Process()`를 호출하세요.
4. 첫 번째 작업 결과를 읽고 `ToFile()`에서 반환된 출력 경로를 출력하세요.

```cpp
#include <Aspose.PDF.Cpp/LowCode/Security/Security.h>
#include <Aspose.PDF.Cpp/LowCode/Security/EncryptionOptions.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <Aspose.PDF.Cpp/LowCode/ResultContainer.h>
#include <Aspose.PDF.Cpp/LowCode/IOperationResult.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileResult.h>
#include <system/string.h>
#include <system/console.h>
#include <system/collections/list.h>
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void EncryptPdf(String inputFile, String outputFile, String ownerPassword, String userPassword)
    {
        auto processor = MakeObject<Aspose::Pdf::LowCode::Security>();
        auto options = MakeObject<EncryptionOptions>(ownerPassword, userPassword,
            Aspose::Pdf::Facades::DocumentPrivilege::get_ForbidAll(),
            Aspose::Pdf::CryptoAlgorithm::AESx256);
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        auto result = processor->Process(options)->get_ResultCollection()->idx_get(0);
        Console::WriteLine(u"Encrypted PDF saved to: " + result->ToFile());
    }
}
```

## PDF 문서에 가시적 디지털 서명 추가하기

PDF 문서의 첫 번째 페이지에 서명하고 지정된 사각형 영역에 가시적 서명을 배치합니다. 적어도 한 페이지를 포함하는 PDF와 개인 키를 포함하는 PFX 또는 P12 인증서를 사용합니다.

1. [Signature](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/signature/) 프로세서를 생성하고, 인증서 경로와 비밀번호를 사용하여 [SignOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/signoptions/)를 초기화하세요.
2. 페이지 번호를 1로 설정하고 서명 가시성을 활성화하며, 사각형 영역 및 서명 이유를 지정하세요.
3. 입력 및 출력 PDF 경로를 추가한 후, 서명된 PDF를 저장하기 위해 `Process()`를 호출하세요.

```cpp
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <Aspose.PDF.Cpp/LowCode/Signature/Signature.h>
#include <Aspose.PDF.Cpp/LowCode/Signature/SignOptions.h>
#include <Aspose.PDF.Cpp/LowCode/IDataSource.h>
#include <system/string.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void SignPdf(String inputFile, String outputFile, String certificateFile, String certificatePassword)
    {
        auto processor = MakeObject<Signature>();
        // Supply a PFX/P12 certificate containing the private key.
        auto options = MakeObject<SignOptions>(certificateFile, certificatePassword);
        options->set_PageNumber(1);
        options->set_Visible(true);
        options->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(50, 50, 250, 120));
        options->set_Reason(u"Document approval");
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

## PDF에 표(Table)를 추가합니다

기존 PDF에 헤더 행과 데이터 행을 각각 하나씩 포함하는 두 열 표를 추가합니다.

1. [TableGenerator](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/tablegenerator/) 및 [TableOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/tableoptions/)를 생성하고, 입력 및 출력 PDF 경로를 추가하세요.
2. 옵션에서 AddTable 메서드를 호출한 후, [TableBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/tablebuilder/) 및 [TableRowBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/tablerowbuilder/)를 사용하여 각각 두 셀을 가진 두 행을 생성하세요.
3. [TableCellBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/tablecellbuilder/)를 사용하여 각 셀에 텍스트 조각을 추가한 후, Process 메서드를 호출하여 PDF를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/LowCode/PdfGenerator/TableGenerator.h>
#include <Aspose.PDF.Cpp/LowCode/PdfGenerator/TableOptions.h>
#include <Aspose.PDF.Cpp/LowCode/PdfGenerator/Builder/TableRowBuilder.h>
#include <Aspose.PDF.Cpp/LowCode/PdfGenerator/Builder/TableCellBuilder.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>
#include <Aspose.PDF.Cpp/Generator/BaseParagraph.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <system/array.h>
namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void AddTableToPdf(String inputFile, String outputFile)
    {
        auto processor = MakeObject<TableGenerator>();
        auto options = MakeObject<TableOptions>();
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));

        auto table = options->AddTable();
        auto header = table->AddRow();
        header->AddCell()->AddParagraph(MakeArray<SharedPtr<Aspose::Pdf::BaseParagraph>>({
            MakeObject<Aspose::Pdf::Text::TextFragment>(u"Document") }));
        header->AddCell()->AddParagraph(MakeArray<SharedPtr<Aspose::Pdf::BaseParagraph>>({
            MakeObject<Aspose::Pdf::Text::TextFragment>(u"Status") }));

        auto row = table->AddRow();
        row->AddCell()->AddParagraph(MakeArray<SharedPtr<Aspose::Pdf::BaseParagraph>>({
            MakeObject<Aspose::Pdf::Text::TextFragment>(u"Annual report") }));
        row->AddCell()->AddParagraph(MakeArray<SharedPtr<Aspose::Pdf::BaseParagraph>>({
            MakeObject<Aspose::Pdf::Text::TextFragment>(u"Approved") }));
        processor->Process(options);
    }
}
```

## 두 PDF 문서 병합하기

두 PDF 파일을 하나의 파일로 결합합니다. 첫 번째 입력 파일의 페이지가 두 번째 입력 파일의 페이지보다 먼저 나타납니다.

1. [Merger](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/merger/) 및 [MergeOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/mergeoptions/) 생성하기
2. 페이지 표시 순서에 따라 두 입력 PDF 경로를 추가하세요.
3. 출력 PDF 경로를 추가하고 `Process()`를 호출하여 병합된 파일을 작성합니다.

```cpp
#include <Aspose.PDF.Cpp/LowCode/Merger/Merger.h>
#include <Aspose.PDF.Cpp/LowCode/Merger/MergeOptions.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void MergePdfDocuments(String firstInputFile, String secondInputFile, String outputFile)
    {
        auto processor = MakeObject<Merger>();
        auto options = MakeObject<MergeOptions>();
        // Input order determines the page order in the merged document.
        options->AddInput(MakeObject<FileDataSource>(firstInputFile));
        options->AddInput(MakeObject<FileDataSource>(secondInputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

전체 API는 [Aspose.PDF C++ API 참조](https://reference.aspose.com/pdf/cpp/)를 참조하십시오.
