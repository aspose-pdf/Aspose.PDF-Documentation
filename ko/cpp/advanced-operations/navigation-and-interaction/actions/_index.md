---
title: "C++에서 PDF 작업 사용"
linktitle: "작업"
type: docs
weight: 20
url: /ko/cpp/actions/
description: "Aspose.PDF for C++를 사용하여 문서 및 페이지 작업, 내비게이션 버튼, 인쇄 및 숨기기 버튼, 폼 제출 작업을 추가합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 작업 및 대화형 버튼 구성"
Abstract: "Aspose.PDF for C++를 사용하여 PDF 문서 및 페이지 작업을 생성합니다. 예제에는 내비게이션 컨트롤과 인쇄, 체크박스 숨기기, 폼 데이터 제출용 버튼도 추가됩니다."
---

PDF 작업은 출력 파일에 저장되며 지원되는 뷰어에서 트리거되면 실행됩니다. 자바스크립트 및 제출 예제는 로컬 서비스 http://localhost:3000.를 참조합니다. 페이지 작업 추가 또는 제거에는 최소 세 개의 입력 페이지가 필요합니다.

예제를 실행하여 파일을 저장하기 전에 Aspose.PDF for C++ SDK를 구성하고 출력 디렉터리를 생성합니다. 스니펫은 소스 포함, 함수 매개변수, 좌표 및 작업 설정을 유지하며, 프로젝트 러너 헤더는 생략합니다.

## 문서 JavaScript 작업 추가

PDF의 열기, 저장 및 인쇄에 대한 JavaScript 작업 설정. 기능 이름과 달리, 이 예제는 LaunchAction 객체가 아닌 JavaScriptAction 객체를 생성합니다. URLs는 http://localhost:3000.에서 로컬 서비스를 대상으로 합니다.

1. 입력 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 각 launchURL 스크립트에 대해 [JavascriptAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/javascriptaction/)를 생성하세요.
1. 문서 [OpenAction](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/set_openaction/)를 설정하세요.
1. BeforeSaving 및 BeforePrinting을(를) [DocumentActionCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/documentactioncollection/)를 통해 설정하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DocumentActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/JavascriptAction.h>
#include <Aspose.PDF.Cpp/PageActionCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void AddLaunchActions(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->set_OpenAction(MakeObject<JavascriptAction>(u"app.launchURL('http://localhost:3000/open');"));
    document->get_Actions()->set_BeforeSaving(
    MakeObject<JavascriptAction>(u"app.launchURL('http://localhost:3000/save');"));
    document->get_Actions()->set_BeforePrinting(
    MakeObject<JavascriptAction>(u"app.launchURL('http://localhost:3000/print');"));

    document->Save(outputFile);
}
```

## 페이지 열기 및 닫기 작업 추가

최소 3페이지를 필요로 하며, 3페이지에서 동작을 설정합니다. 해당 페이지를 열 때는 XYZ 목적지를 갖는 GoToAction을 사용하고, 닫을 때는 JavaScript를 통해 로컬 URL을 호출합니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) 개수를 확인하고, 3 미만일 경우 반환합니다.
1. 3쪽을 선택하고 줌 1에서 [GoToAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotoaction/)를 생성하며, 이때 [XYZExplicitDestination](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/xyzexplicitdestination/)를 사용하세요.
1. OnOpen 및 OnClose를 [PageActionCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pageactioncollection/)를 통해 할당합니다.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DocumentActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToAction.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/JavascriptAction.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/XYZExplicitDestination.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageActionCollection.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void AddPageActions(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    if (document->get_Pages()->get_Count() < 3) {
        std::cout << "Error: The document does not have at least 3 pages." << std::endl;
        return;
    }

    auto page = document->get_Pages()->idx_get(3);
    auto action = MakeObject<GoToAction>(page);
    action->set_Destination(MakeObject<XYZExplicitDestination>(page, 0, page->get_PageInfo()->get_Height(), 1));
    page->get_Actions()->set_OnOpen(action);
    page->get_Actions()->set_OnClose(
    MakeObject<JavascriptAction>(u"app.launchURL('http://localhost:3000/page/3');"));

    document->Save(outputFile);
}
```

## 페이지 동작 제거

3쪽에 연결된 동작을 제거합니다. PDF의 쪽 수가 3보다 적다면 메시지를 출력하고 저장하지 않고 종료합니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)의 쪽 수를 확인하세요.
1. 페이지 3을 선택하고 [PageActionCollection::RemoveActions()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pageactioncollection/removeactions/)를 호출하세요.
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 결과를 저장하세요.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DocumentActionCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageActionCollection.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void RemovePageActions(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    if (document->get_Pages()->get_Count() < 3) {
        std::cout << "Error: The document does not have at least 3 pages." << std::endl;
        return;
    }

    auto page = document->get_Pages()->idx_get(3);
    page->get_Actions()->RemoveActions();

    document->Save(outputFile);
}
```

## 페이지 탐색 버튼 추가

각 페이지에 첫 페이지, 이전 페이지, 다음 페이지, 마지막 페이지 버튼을 추가하세요. 첫 페이지에서는 첫 페이지 및 이전 페이지 버튼이 읽기 전용이며, 마지막 페이지에서는 다음 페이지 및 마지막 페이지 버튼이 읽기 전용입니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 사용하여 입력 PDF를 여세요.
1. 문서 [Pages](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_pages/)를 반복 처리하세요.
1. 각 페이지에 [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) 개체를 네 개 생성하고, 레이블 및 외관을 구성하세요.
1. [Field](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/field/) 속성을 통해 문서 경계에서 읽기 전용(ReadOnly)을 설정하세요.
1. 해당 [PredefinedAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/predefinedaction/) 값에 대해 [NamedAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/namedaction/) 개체를 할당합니다.
1. [Form::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/add/)와 함께 필드를 추가하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)와 함께 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Characteristics.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WidgetAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/NamedAction.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/PredefinedAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Forms;

void AddNavigationButtons(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    int totalPages = document->get_Pages()->get_Count();

    for (const auto& page : document->get_Pages()) {
        auto firstPageButton = MakeObject<ButtonField>(page, MakeObject<Rectangle>(10, 10, 110, 40, true));
        firstPageButton->set_PartialName(u"First Page");
        firstPageButton->set_Value(u"First Page");
        firstPageButton->get_Characteristics()->set_Border(Color::get_Red()->ToRgb());
        firstPageButton->get_Characteristics()->set_Background(Color::get_Orange()->ToRgb());
        firstPageButton->set_ReadOnly(document->get_Pages()->IndexOf(page) == 1);
        firstPageButton->get_Actions()->set_OnReleaseMouseBtn(
        MakeObject<NamedAction>(PredefinedAction::FirstPage));
        document->get_Form()->Add(System::StaticCast<Field>(firstPageButton));

        auto previousPageButton = MakeObject<ButtonField>(page, MakeObject<Rectangle>(120, 10, 220, 40, true));
        previousPageButton->set_PartialName(u"Previous Page");
        previousPageButton->set_Value(u"Previous Page");
        previousPageButton->get_Characteristics()->set_Border(Color::get_Red()->ToRgb());
        previousPageButton->get_Characteristics()->set_Background(Color::get_Orange()->ToRgb());
        previousPageButton->set_ReadOnly(document->get_Pages()->IndexOf(page) == 1);
        previousPageButton->get_Actions()->set_OnReleaseMouseBtn(
        MakeObject<NamedAction>(PredefinedAction::PrevPage));
        document->get_Form()->Add(System::StaticCast<Field>(previousPageButton));

        auto nextPageButton = MakeObject<ButtonField>(page, MakeObject<Rectangle>(230, 10, 330, 40, true));
        nextPageButton->set_PartialName(u"Next Page");
        nextPageButton->set_Value(u"Next Page");
        nextPageButton->get_Characteristics()->set_Border(Color::get_Red()->ToRgb());
        nextPageButton->get_Characteristics()->set_Background(Color::get_Orange()->ToRgb());
        nextPageButton->set_ReadOnly(document->get_Pages()->IndexOf(page) == totalPages);
        nextPageButton->get_Actions()->set_OnReleaseMouseBtn(
        MakeObject<NamedAction>(PredefinedAction::NextPage));
        document->get_Form()->Add(System::StaticCast<Field>(nextPageButton));

        auto lastPageButton = MakeObject<ButtonField>(page, MakeObject<Rectangle>(340, 10, 440, 40, true));
        lastPageButton->set_PartialName(u"Last Page");
        lastPageButton->set_Value(u"Last Page");
        lastPageButton->get_Characteristics()->set_Border(Color::get_Red()->ToRgb());
        lastPageButton->get_Characteristics()->set_Background(Color::get_Orange()->ToRgb());
        lastPageButton->set_ReadOnly(document->get_Pages()->IndexOf(page) == totalPages);
        lastPageButton->get_Actions()->set_OnReleaseMouseBtn(
        MakeObject<NamedAction>(PredefinedAction::LastPage));
        document->get_Form()->Add(System::StaticCast<Field>(lastPageButton));
    }

    document->Save(outputFile);
}
```

## 인쇄 버튼 추가

페이지 1에 1단위 테두리를 가진 인쇄 버튼을 만들고, 동작 이름을 File_Print로 지정하세요.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 사용하여 입력 PDF를 여세요.
1. 페이지 1에 [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/)를 생성하세요.
1. [NamedAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/namedaction/)를 File_Print와 연결하여 마우스 버튼 해제 이벤트에 할당하세요.
1. [Border](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/border/)를 구성하고 [Form::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/add/)를 통해 필드를 추가하세요.
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 결과를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Border.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WidgetAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/NamedAction.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/PredefinedAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Forms;

void AddNamedActionPrint(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);

    auto rect = MakeObject<Rectangle>(10, 10, 100, 40, true);
    auto printButton = MakeObject<ButtonField>(page, rect);
    printButton->set_PartialName(u"printButton");
    printButton->set_Value(u"Print");
    printButton->get_Actions()->set_OnReleaseMouseBtn(
    MakeObject<NamedAction>(PredefinedAction::File_Print));

    auto border = MakeObject<Border>(printButton);
    border->set_Width(1);
    printButton->set_Border(border);

    document->get_Form()->Add(printButton, 1);
    document->Save(outputFile);
}
```

## 체크박스를 숨기는 버튼 추가

체크박스 필드를 수집하여 1쪽에 ‘체크박스 숨기기’ 버튼을 생성합니다. 이 버튼은 소스 함수 이름에 NamedAction이 포함되어 있음에도 불구하고 HideAction을 사용합니다.

1. PDF 입력을 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 양식에서 [CheckboxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/checkboxfield/) 개체를 수집하세요.
1. 1쪽에 [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/)를 생성하세요.
1. 숨기기 플래그가 true로 설정된 [HideAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/hideaction/)를 수집된 주석에 할당합니다.
1. [Form::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/add/)를 사용하여 버튼을 추가하세요.
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 결과를 저장하세요.

```cpp
#include <system/collections/list.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WidgetAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/CheckboxField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/HideAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Forms;

void AddNamedActionHide(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto checkboxes = MakeObject<System::Collections::Generic::List<SharedPtr<Annotation>>>();
    for (const auto& field : document->get_Form()) {
        if (System::ExplicitCast<CheckboxField>(field)) {
            checkboxes->Add(System::ExplicitCast<WidgetAnnotation>(field));
        }
    }

    auto rect = MakeObject<Rectangle>(10, 410, 140, 440, true);
    auto hideButton = MakeObject<ButtonField>(document->get_Pages()->idx_get(1), rect);
    hideButton->set_PartialName(u"HideButton");
    hideButton->set_Value(u"Hide Checkboxes");
	auto checkboxArray = checkboxes->ToArray();
	auto hideAction = MakeObject<HideAction>(checkboxArray, true);
    hideButton->get_Actions()->set_OnReleaseMouseBtn(hideAction);

    document->get_Form()->Add(hideButton, 1);
    document->Save(outputFile);
}
```

## 양식 제출 버튼 추가하기

http://localhost:3000/submit.를 대상으로 하는 제출 버튼 추가하기. PDF를 생성해도 데이터가 제출되지 않습니다. 이 버튼은 ExportFormat 및 SubmitCoordinates 플래그를 결합하는 작업을 수행합니다.

1. 입력 필드 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [SubmitFormAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/submitformaction/)를 생성하세요.
1. URL을 [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/)로 설정하고 액션에 할당합니다.
1. [SubmitFormAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/submitformaction/)에 플래그를 설정하세요.
1. [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/)를 생성하고, 해당 릴리스 이벤트에 액션을 할당한 후 [Form::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/add/)에 등록합니다.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WidgetAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/SubmitFormAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Forms;

void AddSubmitAction(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto submitAction = MakeObject<SubmitFormAction>();
    auto submitUrl = MakeObject<FileSpecification>();
    submitUrl->set_FileSystem(u"URL");
    submitUrl->set_Name(u"http://localhost:8080/submit");
    submitAction->set_Url(submitUrl);
    submitAction->set_Flags(SubmitFormAction::ExportFormat | SubmitFormAction::SubmitCoordinates);

    auto rect = MakeObject<Rectangle>(10, 10, 100, 40, true);
    auto submitButton = MakeObject<ButtonField>(document->get_Pages()->idx_get(1), rect);
    submitButton->set_PartialName(u"SubmitButton");
    submitButton->set_Value(u"Submit");
    submitButton->get_Actions()->set_OnReleaseMouseBtn(submitAction);

    document->get_Form()->Add(submitButton, 1);
    document->Save(outputFile);
}
```
