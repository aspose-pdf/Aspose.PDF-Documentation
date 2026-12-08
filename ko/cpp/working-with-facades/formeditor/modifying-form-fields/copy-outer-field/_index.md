---
title: "C++에서 외부 필드 복사"
linktitle: "외부 필드 복사"
type: docs
weight: 30
url: /ko/cpp/copy-outer-field/
description: "Aspose.PDF 내의 FormEditor 페이스드를 사용한 C++에서 외부 필드 복사"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "FormEditor 페이스드를 사용한 외부 필드 복사"
Abstract: "새 단일 페이지 대상 PDF를 생성하고 출처 PDF에서 이름을 복사하여 배치합니다."
---

이 작업에 [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)를 사용합니다. 아래 예제는 원래 C++ 코드 및 API 참조 단계를 유지합니다.

## 외부 필드 복사

새로운一页 문서인 PDF를 생성하고, 소스 PDF의 ‘First Name’을 해당 문서에 복사합니다.

1. [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)를 생성하세요.
1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하거나 열고, 아래 그림과 같이 페이지를 준비합니다.
1. PDF의 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 연결합니다.
1. 다른 PDF에서 [FormEditor::CopyOuterField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/copyouterfield/)를 사용하여 필드를 복사하세요.
1. 결과로 생성된 PDF를 [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/)와 함께 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CopyOuterField(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();

    document->get_Pages()->Add();
    document->Save(outputFile);

    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(outputFile);
    editor->CopyOuterField(inputFile, u"First Name", 1, 200, 600);
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
