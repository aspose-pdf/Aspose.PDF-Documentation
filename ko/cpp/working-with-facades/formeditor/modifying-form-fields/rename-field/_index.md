---
title: "C++에서 필드 이름 변경"
linktitle: "필드 이름 변경"
type: docs
weight: 70
url: /ko/cpp/rename-field/
description: "Aspose.PDF 내의 FormEditor 페이サ드를 사용한 C++에서 필드 이름 변경."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "FormEditor 페이서드를 사용한 필드 이름 변경"
Abstract: "시(City)를 읍(Town)으로 이름 변경."
---

이 작업에 [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)을(를) 사용합니다. 아래 예제는 원래의 C++ 코드와 API 참조 단계를 그대로 유지합니다.

## 필드 이름 변경

도시를 읍으로 이름 바꾸기.

1. [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) 생성하기.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)에 바인딩하기.
1. 필드 이름을 [FormEditor::RenameField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/renamefield/)로 바꾸기.
1. 결과물인 PDF를 [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/)로 저장하기.

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void RenameField(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->RenameField(u"City", u"Town");
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
