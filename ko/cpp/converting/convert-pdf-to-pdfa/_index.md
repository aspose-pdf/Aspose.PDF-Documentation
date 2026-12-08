---
title: "C++에서 PDF를 PDF/A(으)로 변환"
linktitle: "PDF를 PDF/A(으)로 변환"
type: docs
weight: 100
url: /ko/cpp/convert-pdf-to-pdfa/
description: "로깅, 글꼴 대체, 첨부 파일 및 자동 태깅 기능을 포함하여 PDF를 PDF/A-1b, PDF/A-3a, 또는 PDF/A-4(으)로 변환"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++를 사용하여 PDF를 PDF/A(으)로 내보내기"
Abstract: "변환 보고서와 선택적 글꼴 대체, 첨부 파일 임베딩, 자동 태깅 기능을 포함한 PDF/A 출력 생성. 별도의 예제는 변환된 PDF를 저장하지 않고 PDF/A-1b를 검증합니다."
---

로깅, 글꼴 대체, 첨부 파일 및 자동 태깅 기능을 포함하여 PDF를 PDF/A-1b, PDF/A-3a, 또는 PDF/A-4(으)로 변환

이러한 함수를 실행하기 전에 Aspose.PDF for C++ SDK를 구성하세요. 기존 입력 파일과 쓰기 가능한 대상 경로를 전달하고, 필요한 경우 먼저 출력 디렉터리를 생성하세요. 각 함수는 독립적인 예제이며, 해당 옵션은 다른 예제로 전달되지 않습니다.

변환 예제는 선택된 표준에 부합하지 않는 요소를 제거할 수 있는 `ConvertErrorAction::Delete`를 사용합니다. 변환 로그를 검토하고, 해당 결과가 해당 표준을 준수한다고 가정하기 전에 저장된 PDF의 적합성을 검증하십시오. 예제에서는 `Convert()`의 반환 값에 대한 확인을 수행하지 않습니다.

## PDF를 PDF/A-1b(으)로 변환

PDF_A_1B(으)로 변환하고, 출력 PDF와 같은 위치에 .log.xml 변환 보고서를 작성합니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. `outputFile`에서 `.log.xml` 보고서 경로를 파생시킵니다.
1. [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/)에 대해 `PdfFormat::PDF_A_1B`를 선택하고 `ConvertErrorAction::Delete`를 사용하세요.
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 결과를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfA(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(logFile, PdfFormat::PDF_A_1B, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## 누락된 글꼴 대체

AgencyFB를 찾아보세요. 없을 경우, PDF/A-1b 로 변환하기 전에 AgencyFB에서 Arial로 SimpleFontSubstitution을 등록하십시오. Arial이 설치되어 있는지 확인하십시오.

1. [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/)를 사용하여 AgencyFB를 찾으세요. 없을 경우, AgencyFB에서 Arial로 [SimpleFontSubstitution](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/simplefontsubstitution/)를 추가하십시오.
1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 변환 보고서 경로를 유도하고 `PdfFormat::PDF_A_1B`를 선택합니다.
1. 선택한 형식과 `ConvertErrorAction::Delete`를 사용하여 [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/)를 호출하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Exceptions/FontNotFoundException.h>
#include <Aspose.PDF.Cpp/CommonData/Text/Fonts/FontSubstitutions/SimpleFontSubstitution.h>
#include <Aspose.PDF.Cpp/CommonData/Text/Fonts/FontSubstitutions/FontSubstitutionCollection.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfAWithFontSubstitution(String inputFile, String outputFile)
	{
		try {
			Aspose::Pdf::Text::FontRepository::FindFont(u"AgencyFB");
		}
		catch (FontNotFoundException&) {
			Aspose::Pdf::Text::FontRepository::get_Substitutions()->Add(MakeObject<Aspose::Pdf::Text::SimpleFontSubstitution>(u"AgencyFB", u"Arial"));
		}
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(logFile, PdfFormat::PDF_A_1B, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## 첨부 파일이 포함된 PDF를 변환합니다

첨부 파일을 열고 원본 파일 이름과 설명 'Image attachment'로 임베딩한 후 PDF_A_3A로 변환합니다. 저장 시까지 첨부 파일 스트림을 사용 가능하게 유지합니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 변환 보고서 경로를 유도하고 읽기 가능 스트림으로 `attachmentFile`를 엽니다.
1. 원본 첨부 파일 이름으로 [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/)를 생성하고 문서의 [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/)에 추가하세요.
1. [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/)를 사용하여 `PdfFormat::PDF_A_3A`로 변환하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <system/io/file.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfAWithAttachment(String inputFile, String attachmentFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		auto attachment = System::IO::File::OpenRead(attachmentFile);
		auto attachmentName = System::IO::Path::GetFileName(attachmentFile);
		document->get_EmbeddedFiles()->Add(MakeObject<FileSpecification>(attachment, attachmentName, u"Image attachment"));
		document->Convert(logFile, PdfFormat::PDF_A_3A, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## 자동 태깅 활성화

PdfFormatConversionOptions를 PDF_A_1B로 구성하고 AutoTaggingSettings를 활성화한 후 변환 전에 HeadingRecognitionStrategy::Auto를 선택합니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 보고서 경로, `PDF_A_1B` 및 `ConvertErrorAction::Delete`를 사용하여 [PdfFormatConversionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformatconversionoptions/)를 생성하세요.
1. [AutoTaggingSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf/autotaggingsettings/)를 생성하고, `EnableAutoTagging`를 `true`로 설정한 후 `HeadingRecognitionStrategy::Auto`를 선택하세요.
1. 태깅 설정을 변환 옵션에 할당하고, 해당 옵션을 [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/)에 전달합니다.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/AutoTaggingSettings.h>
#include <Aspose.PDF.Cpp/PdfToMarkdown/MarkdownOptions/HeadingRecognitionStrategy.h>
#include <Aspose.PDF.Cpp/PdfFormatConversionOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfAWithAutomaticTagging(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		auto options = MakeObject<PdfFormatConversionOptions>(logFile, PdfFormat::PDF_A_1B, ConvertErrorAction::Delete);
		auto tagging = MakeObject<AutoTaggingSettings>();
		tagging->set_EnableAutoTagging(true);
		tagging->set_HeadingRecognitionStrategy(HeadingRecognitionStrategy::Auto);
		options->set_AutoTaggingSettings(tagging);
		document->Convert(options);
		document->Save(outputFile);
	}
}
```

## PDF를 PDF/A-4로 변환합니다

먼저 PDF 버전 2.0으로 변환한 후 PDF_A_4로 변환합니다. 예제는 별도의 .pdf20.log.xml 및 .log.xml 보고서를 작성합니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. `outputFile`에서 별도의 `.pdf20.log.xml` 및 `.log.xml` 보고서 경로를 파생시킵니다.
1. [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/)를 `PdfFormat::v_2_0`에 대해, 그리고 `PdfFormat::PDF_A_4`에 대해서도 각각 호출하며, 두 호출 모두 `ConvertErrorAction::Delete`를 사용하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfA4(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(System::IO::Path::ChangeExtension(outputFile, u".pdf20.log.xml"), PdfFormat::v_2_0, ConvertErrorAction::Delete);
		document->Convert(logFile, PdfFormat::PDF_A_4, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## PDF/A-1b 준수 여부를 검증합니다

PDF_A_1B에 대해 Validate()를 호출하고 그 부울(Boolean) 결과를 출력합니다. 여기서 outputFile은 검증 보고서 경로이며 PDF 파일이 아닙니다. 예제에서는 입력 PDF를 수정하거나 저장하지 않습니다.

1. 입력 PDF를 여세요.
1. 보고서 경로와 [PdfFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/)::PDF_A_1B를 사용하여 [Document::Validate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/validate/)를 호출하세요.
1. 유효성 검사가 성공했는지를 출력하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <iostream>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ValidatePdfA(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		const bool isValid = document->Validate(outputFile, PdfFormat::PDF_A_1B);
		std::cout << (isValid ? "Conforms to PDF/A." : "Does not conform to PDF/A.") << std::endl;
	}
}
```

## 관련 변환 가이드

- [PDF 변환](/pdf/ko/cpp/converting/)
- [PDF/A 규정 준수 정보 제거](/pdf/ko/cpp/convert-pdfa-to-pdf/)
