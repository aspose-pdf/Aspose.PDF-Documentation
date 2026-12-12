---
title: "C++에서 문서 권한 가져오기"
linktitle: "문서 권한 가져오기"
type: docs
weight: 10
url: /ko/cpp/get-document-privileges/
description: "Aspose.PDF의 PdfFileInfo 페이스드를 사용한 C++에서 문서 권한 가져오기."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfFileInfo 페이스드를 사용한 문서 권한 가져오기"
Abstract: "문서의 인쇄, 복사, 편집, 주석, 양식, 접근성 및 조립 권한을 인쇄합니다."
---

이 작업에는 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 사용하세요. 아래 예제는 원래 C++ 코드와 API 참조 단계를 그대로 유지합니다.

## 문서 권한 가져오기

문서의 인쇄, 복사, 편집, 주석, 양식, 접근성 및 조립 권한을 인쇄합니다.

1. 입력 PDF 경로를 사용하여 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)를 생성하세요.
1. [PdfFileInfo::GetDocumentPrivilege()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getdocumentprivilege/)를 사용하여 문서 권한을 읽으세요.
1. [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()`를 사용하여 패사드를 닫으세요.
1. 예제에 표시된 결과 또는 진단 메시지를 인쇄합니다.

```cpp
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_FileInfo
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void GetDocumentPrivileges(String inputFile)
	{
		auto pdfInfo = MakeObject<PdfFileInfo>(inputFile);
		auto privileges = pdfInfo->GetDocumentPrivilege();

		std::cout << "Document Privileges:" << std::endl;
		std::cout << "  Can Print: " << privileges->get_AllowPrint() << std::endl;
		std::cout << "  Can Degraded Print: " << privileges->get_AllowDegradedPrinting() << std::endl;
		std::cout << "  Can Copy: " << privileges->get_AllowCopy() << std::endl;
		std::cout << "  Can Modify Contents: " << privileges->get_AllowModifyContents() << std::endl;
		std::cout << "  Can Modify Annotations: " << privileges->get_AllowModifyAnnotations() << std::endl;
		std::cout << "  Can Fill In: " << privileges->get_AllowFillIn() << std::endl;
		std::cout << "  Can Screen Readers: " << privileges->get_AllowScreenReaders() << std::endl;
		std::cout << "  Can Assembly: " << privileges->get_AllowAssembly() << std::endl;
		pdfInfo->Close();
	}
} // namespace Facades::Examples::PDF_FileInfo
```
