---
title: "C++에서 텍스트 상자 필드 만들기"
linktitle: "텍스트 상자 필드 만들기"
type: docs
weight: 60
url: /ko/cpp/create-textbox-field/
description: "Aspose.PDF의 FormEditor 파사드를 사용하여 C++에서 텍스트 상자 필드 만들기."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "FormEditor 파사드를 사용하여 텍스트 상자 필드 만들기"
Abstract: "페이지 1에 first_name 및 last_name 텍스트 필드를 추가하고 초기 값으로 Alexander와 Smith를 지정합니다."
---

이 작업에 [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)를 사용합니다. 아래 예제는 원래 C++ 코드와 API 참조 단계를 그대로 유지합니다.

## 텍스트 상자 필드 만들기

첫 번째 페이지에 first_name 및 last_name 텍스트 필드를 추가하고 초기 값으로 Alexander와 Smith를 설정합니다.

1. [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)를 생성하세요.
1. PDF 입력 필드를 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)에 바인딩합니다.
1. [FormEditor::AddField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/addfield/)를 사용하여 필드를 생성하세요.
1. 결과로 생성된 PDF를 [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/FieldType.h>
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void CreateTextBoxField(String inputFile, String outputFile)
	{
		auto editor = MakeObject<FormEditor>();

		editor->BindPdf(inputFile);
		editor->AddField(FieldType::Text, u"first_name", u"Alexander", 1, 50, 570, 150, 590);
		editor->AddField(FieldType::Text, u"last_name", u"Smith", 1, 235, 570, 330, 590);
		editor->SaveableFacade::Save(outputFile);
	}
} // namespace Facades::Examples::PDF_FormEditor
```
