---
title: "PDF/E를 C++에서 변환 및 검증"
linktitle: "PDF를 PDF/E(으)로 변환"
type: docs
weight: 110
url: /ko/cpp/convert-pdf-to-pdfe/
description: "PDF를 PDF/E-1(으)로 변환하고 PDF/E-1 표준에 따라 문서를 검증"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++을 사용해 PDF를 PDF/E(으)로 내보내기"
Abstract: "문서를 PDF/E-1(으)로 변환하고 변환 보고서를 생성합니다. 기존 PDF를 PDF/E-1(으)로 검증하고 수정하지 않고 결과를 인쇄합니다."
---

PDF를 PDF/E-1(으)로 변환하고 PDF/E-1 표준에 따라 문서를 검증

이 함수들을 실행하기 전에 Aspose.PDF for C++ SDK를 구성하세요. 기존 입력 파일과 쓰기 가능한 대상 경로를 전달하고, 필요한 경우 먼저 출력 디렉터리를 생성하세요. 각 함수는 독립적인 예제이며, 설정 옵션은 다른 예제로 전달되지 않습니다.

변환 예제는 `ConvertErrorAction::Delete`를 사용하며, 이는 선택한 표준을 준수할 수 없는 요소를 제거할 수 있습니다. 변환 로그를 검토하고, PDF가 해당 표준을 준수하는지 확인하기 전에 저장된 결과를 검증하십시오. 예제는 `Convert()`의 반환 값을 검사하지 않습니다.

## PDF를 PDF/E-1(으)로 변환합니다

PdfFormat::PDF_E_1을 사용하여 .log.xml 변환 보고서를 작성하고, 생성된 PDF를 저장합니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. `outputFile`에서 `.log.xml` 보고서 경로를 유도합니다.
1. `PdfFormat::PDF_E_1`를 [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) 및 `ConvertErrorAction::Delete`로 변환하세요.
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

	void ConvertPdfToPdfE(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(logFile, PdfFormat::PDF_E_1, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## PDF/E-1 준수 여부를 검증합니다

PDF_E_1에 대해 Validate()를 호출하고 그 논리적 결과를 출력합니다. outputFile은 변환된 PDF가 아니라 검증 보고서의 이름입니다. 입력 문서는 저장되거나 수정되지 않습니다.

1. 입력된 PDF를 여세요.
1. 보고서 경로와 [PdfFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/)::PDF_E_1를 인자로 하여 [Document::Validate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/validate/)를 호출하세요.
1. 문서가 준수하는지 여부를 인쇄합니다.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <iostream>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ValidatePdfE(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		const bool isValid = document->Validate(outputFile, PdfFormat::PDF_E_1);
		std::cout << (isValid ? "Conforms to PDF/E." : "Does not conform to PDF/E.") << std::endl;
	}
}
```

## 관련 변환 가이드

- [PDF 변환](/pdf/ko/cpp/converting/)
