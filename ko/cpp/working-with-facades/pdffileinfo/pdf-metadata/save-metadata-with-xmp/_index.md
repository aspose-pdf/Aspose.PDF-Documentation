---
title: "C++에서 XMP를 사용하여 메타데이터 저장"
linktitle: "XMP를 사용하여 메타데이터 저장"
type: docs
weight: 30
url: /ko/cpp/save-metadata-with-xmp/
description: "Aspose.PDF 내의 PdfFileInfo 파사드를 사용하여 C++에서 XMP로 메타데이터 저장"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfFileInfo 파사드를 사용하여 XMP로 메타데이터 저장"
Abstract: "주제, 제목, 키워드 및 작성자를 설정하고, 업데이트된 문서 정보를 XMP로 저장합니다."
---

이 작업에 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)을(를) 사용합니다. 아래 예제는 원래의 C++ 코드와 API 참조 단계를 그대로 유지합니다.

## XMP로 정보 저장

주제, 제목, 키워드 및 제작자를 설정하고, 업데이트된 문서 정보를 XMP로 저장합니다.

1. 입력 PDF 경로를 사용하여 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 생성하세요.
1. 예제 값을 사용하여 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 통해 주제를 설정하세요.
1. 예제 값을 사용하여 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 통해 제목을 설정하세요.
1. 예제 값을 사용하여 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 통해 키워드를 설정하세요.
1. 예제 값을 사용하여 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 통해 제작자를 설정하세요.
1. [PdfFileInfo::SaveNewInfoWithXmp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/savenewinfowithxmp/)를 사용하여 문서 정보 및 XMP를 저장하세요.
1. [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()`를 사용하여 페이스드를 닫으세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileInfo
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void SaveInfoWithXmp(String inputFile, String outputFile)
	{
		auto pdfInfo = MakeObject<PdfFileInfo>(inputFile);
		pdfInfo->set_Subject(u"Aspose PDF for C++");
		pdfInfo->set_Title(u"Aspose PDF for C++");
		pdfInfo->set_Keywords(u"Aspose, PDF, C++");
		pdfInfo->set_Creator(u"Aspose Team");
		pdfInfo->SaveNewInfoWithXmp(outputFile);
		pdfInfo->Close();
	}
} // namespace Facades::Examples::PDF_FileInfo
```
