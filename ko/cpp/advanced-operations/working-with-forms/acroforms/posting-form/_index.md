---
title: "C++에서 PDF 양식 제출 작업 추가"
linktitle: "양식 게시"
type: docs
weight: 60
url: /ko/cpp/posting-form/
description: "Aspose.PDF for C++를 사용하여 PDF에 제출 버튼 추가 또는 명시적 SubmitFormAction 구성"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 제출 버튼 및 제출 대상 구성"
Abstract: "Aspose.PDF for C++를 사용한 양식 제어 추가 방법 학습. 한 예에서는 FormEditor를 사용하고, 다른 예는 버튼 필드에 SubmitFormAction을 연결합니다."
---

Aspose.PDF for C++를 사용하여 PDF에 제출 버튼 추가 또는 명시적 SubmitFormAction 구성

## FormEditor로 제출 버튼 추가

로컬호스트 URL은 샘플 제출 대상입니다. PDF를 생성해도 양식이 제출되지 않으며, 제출은 지원하는 PDF 뷰어에서 활성화되고 사용 가능한 엔드포인트가 존재할 때 이루어집니다.

1. 입력 및 출력 경로를 사용하여 [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)를 생성하세요.
1. [AddSubmitBtn()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)를 버튼 이름, 1페이지, 캡션, 대상 URL, 사각형 영역과 함께 호출하세요.
1. 편집된 PDF를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>

using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::FormEditor;
void AddSubmitButton(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>(inputFile, outputFile);
    editor->AddSubmitBtn(String(u"submitbutton"), 1, String(u"Submit"),
        String(u"http://localhost/testing/show"), 100, 450, 150, 475);
    editor->Save();
}
```

## 버튼에 제출 액션을 연결합니다

예제는 http://localhost:3000/submit를 로컬 샘플 엔드포인트로 유지합니다. 이를 수신 애플리케이션에 맞게 조정해야 하며, 이 스니펫은 서버를 시작하거나 제출을 수행하지 않습니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [SubmitFormAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/submitformaction/)를 생성하고 [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/)를 통해 URL을 설정하세요.
1. ExportFormat 및 SubmitCoordinates 플래그를 설정하세요.
1. 1페이지에 [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/)를 생성하고, 이름과 캡션을 설정한 후 OnActivated 이벤트를 할당합니다.
1. 1페이지의 [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/)에 버튼을 추가하세요.
1. PDF를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/RadioButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/SubmitFormAction.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>

#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Forms;


void AddSubmitAction(String inputFile, String outputFile)
{

    auto document = MakeObject<Document>(inputFile);
    auto submitAction = MakeObject<SubmitFormAction>();
    submitAction->set_Url(MakeObject<FileSpecification>(String(u"http://localhost:3000/submit")));
    submitAction->set_Flags(SubmitFormAction::ExportFormat | SubmitFormAction::SubmitCoordinates);

    auto submitButton = MakeObject<ButtonField>(
        document->get_Pages()->idx_get(1),
        MakeObject<Aspose::Pdf::Rectangle>(10, 10, 100, 40));
    submitButton->set_PartialName(String(u"SubmitButton"));
    submitButton->set_Value(String(u"Submit"));
    submitButton->set_OnActivated(submitAction);

    document->get_Form()->Add(submitButton, 1);
    document->Save(outputFile);
}
```
