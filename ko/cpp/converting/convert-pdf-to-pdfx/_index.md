---
title: "C++에서 PDF를 PDF/X(으)로 변환"
linktitle: "PDF를 PDF/X(으)로 변환"
type: docs
weight: 115
url: /ko/cpp/convert-pdf-to-pdfx/
description: "변환 옵션, 출력 의도, 선택적 ICC 프로파일을 사용하여 PDF를 PDF/X-4(으)로 변환"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++를 사용하여 PDF를 PDF/X(으)로 내보내기"
Abstract: "FOGRA39 출력 의도를 사용하여 PDF/X-4 변환을 구성합니다. 이 예제는 입력 PDF 옆에 예상 파일이 존재할 경우 ICC 프로파일을 사용합니다."
---

변환 옵션, 출력 의도, 선택적 ICC 프로파일을 사용하여 PDF를 PDF/X-4(으)로 변환

이러한 함수를 실행하기 전에 Aspose.PDF for C++ SDK를 구성합니다. 기존 입력 파일과 쓰기 가능한 대상 경로를 전달하고, 먼저 필요한 모든 출력 디렉터리를 생성합니다. 각 함수는 독립적인 예제이며, 해당 옵션은 다른 예제로 이전되지 않습니다.

변환 예제는 `ConvertErrorAction::Delete`를 사용하며, 이는 선택된 표준에 부합하지 않는 요소를 제거할 수 있습니다. 변환 로그를 검토하고, 해당 보고서의 준수 여부를 신뢰하기 전에 저장된 PDF를 검증하십시오. 예제는 `Convert()`의 반환 값을 확인하지 않습니다.

## PDF를 PDF/X-4(으)로 변환합니다

PDF_X_4 변환 및 FOGRA39 출력 의도를 구성합니다. 입력 PDF와 동일한 디렉터리에 ISOcoated_v2_eci.icc가 존재하면 이를 ICC 프로필로 지정하며, 그렇지 않으면 예제에서 IccProfileFileName을 설정하지 않습니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)(으)로 여세요.
1. 보고서 경로, `PDF_X_4`, 및 `ConvertErrorAction::Delete`를 사용하여 [PdfFormatConversionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformatconversionoptions/)를 생성하세요.
1. 입력 파일과 동일한 디렉터리에 `ISOcoated_v2_eci.icc`가 존재하면, 그 경로를 `IccProfileFileName`에 할당합니다.
1. `FOGRA39`로 초기화된 새 [OutputIntent](https://reference.aspose.com/pdf/cpp/aspose.pdf/outputintent/)를 사용하여 `OutputIntent`를 설정하세요.
1. 옵션을 [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/)에 전달하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/OutputIntent.h>
#include <system/io/file.h>
#include <Aspose.PDF.Cpp/PdfFormatConversionOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfX(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		auto options = MakeObject<PdfFormatConversionOptions>(logFile, PdfFormat::PDF_X_4, ConvertErrorAction::Delete);
		auto profile = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"ISOcoated_v2_eci.icc");
		if (System::IO::File::Exists(profile)) {
			options->set_IccProfileFileName(profile);
		}
		options->set_OutputIntent(MakeObject<OutputIntent>(u"FOGRA39"));
		document->Convert(options);
		document->Save(outputFile);
	}
}
```

## 관련 변환 가이드

- [PDF 변환](/pdf/ko/cpp/converting/)
