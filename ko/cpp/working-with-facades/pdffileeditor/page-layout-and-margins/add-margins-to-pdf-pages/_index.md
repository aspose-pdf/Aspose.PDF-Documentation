---
title: "C++에서 PDF 페이지에 여백 추가"
linktitle: "PDF 페이지에 여백 추가"
type: docs
weight: 10
url: /ko/cpp/add-margins-to-pdf-pages/
description: "Aspose.PDF의 PdfFileEditor 파사드를 사용하여 C++에서 PDF 페이지에 여백 추가"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfFileEditor 파사드를 사용하여 PDF 페이지에 여백 추가"
Abstract: "1페이지와 3페이지의 각 변에 36포인트의 여백 적용"
---

이 작업에는 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)를 사용하세요. 아래 예제는 원래의 C++ 코드 및 API 참조 단계를 그대로 유지합니다.

## PDF 페이지에 여백 추가

페이지 1과 3의 각 쪽에 대해 36포인트 마진을 적용합니다.

1. [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)를 생성하세요.
1. [PdfFileEditor::AddMargins()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/addmargins/)를 사용하여 페이지 마진을 적용하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileEditor
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void AddMarginsToPdfPages(String inputFile, String outputFile)
	{
		auto pdfEditor = MakeObject<PdfFileEditor>();
		pdfEditor->AddMargins(inputFile, outputFile, MakeArray<int32_t>({ 1, 3 }), 36, 36, 36, 36);
	}
} // namespace  Facades::Examples::PDF_FileEditor
```
