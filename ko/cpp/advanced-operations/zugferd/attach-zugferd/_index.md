---
title: "ZUGFeRD 첨부, XML 송장, PDF에 첨부"
linktitle: "ZUGFeRD을(를) PDF에 첨부"
type: docs
weight: 10
url: /ko/cpp/attach-zugferd/
description: "C++에서 송장 XML을(를) PDF에 첨부하고, 관련 파일 메타데이터를 구성한 후 문서를 PDF/A-3A(으)로 변환합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 관련 파일 메타데이터가 포함된 송장 XML 첨부"
Abstract: "Aspose.PDF for C++을(를) 사용하여 기존 송장 XML 파일을 PDF에 임베드하는 방법을 알아봅니다. 첨부 MIME 형식 및 관련 파일 관계를 구성한 후 문서를 PDF/A-3A(으)로 변환합니다."
---

Aspose.PDF for C++을(를) 사용하여 기존 XML 송장을 PDF에 임베드합니다. 이 예제에서는 첨부 MIME 형식 및 관련 파일 관계를 설정하고, 문서에 XML을(를) 추가한 후 결과를 PDF/A-3A(으)로 변환합니다.

## 송장 XML을(를) 첨부하고 PDF/A-3A(으)로 변환

기존 PDF 인보이스와 그 XML 데이터를 제공합니다. 프로젝트를 구성하여 Aspose.PDF for C++를 포함하고 연결하며, 함수를 실행하기 전에 출력 디렉터리를 생성합니다.

1. 소스 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. XML 파일 경로와 설명을 사용하여 [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/)를 생성하세요.
1. [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/)의 MIME 유형을 text/xml로 설정하세요.
1. [AFRelationship](https://reference.aspose.com/pdf/cpp/aspose.pdf/afrelationship/)를 대체(Alternative)로 설정하세요.
1. 키 'factur'을 사용하여 [EmbeddedFileCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/add/)로 첨부 파일을 추가하세요.
1. 변환 로그 경로를 출력 파일 경로에서 파생합니다.
1. [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/)를 호출하며, [PdfFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/)는 PDF_A_3A로, [ConvertErrorAction](https://reference.aspose.com/pdf/cpp/aspose.pdf/converterroraction/)는 Delete로 설정하세요.
1. save the output PDF with [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).


```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/AFRelationship.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>

using namespace System;
using namespace Aspose::Pdf;

namespace AttachZugferdExamples
{
	void AttachInvoiceZugferdFormat(System::String inputFile, System::String invoiceFile, System::String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		String description = u"Invoice metadata conforming to ZUGFeRD standard";
		auto fileSpecification = MakeObject<FileSpecification>(invoiceFile, description);

		fileSpecification->set_MIMEType(u"text/xml");
		fileSpecification->set_AFRelationship(AFRelationship::Alternative);
		document->get_EmbeddedFiles()->Add(u"factur", fileSpecification);

		String logPath = outputFile.Replace(u".pdf", u"_log.xml");
		document->Convert(logPath, PdfFormat::PDF_A_3A, ConvertErrorAction::Delete);
		document->Save(outputFile);

		std::cout << "ZUGFeRD invoice attached to " << outputFile << std::endl;
	}
}
```
