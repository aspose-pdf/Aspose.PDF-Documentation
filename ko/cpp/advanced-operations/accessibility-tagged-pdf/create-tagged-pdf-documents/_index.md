---
title: "C++에서 태그가 지정된 PDF 문서 생성"
linktitle: "Tagged PDF 생성하기"
type: docs
weight: 10
url: /ko/cpp/create-tagged-pdf/
description: "C++에서 제목, 그림, 양식, 목차, 자동 태깅 및 PDF/UA 검증 기능을 포함한 태그가 지정된 PDF 생성"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 Tagged PDF 구조 빌드 및 PDF/UA 검증"
Abstract: "제목, 단락, 그림, 양식 필드, 목차 등을 포함한 태그가 지정된 PDF 콘텐츠 생성 방법 및 Aspose.PDF for C++ 사용법을 학습합니다. 이 예제는 자동 태깅과 PDF/UA-1 검증도 보여줍니다."
---

Aspose.PDF for C++을 사용하여 PDF 콘텐츠의 논리적 구조 트리를 빌드하고, 언어 및 제목 메타데이터를 설정하며, 가시적 콘텐츠를 구조 요소와 연결합니다. 본 페이지에서는 태그가 지정된 문서 생성, 텍스트 스타일링, 이미지, 양식 필드, 목차, 자동 태깅 및 검증에 대해 다룹니다.

## 간단한 태그가 지정된 PDF 생성

논리적 구조 트리에 제목과 문단이 있는 문서를 작성합니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/)를 사용하여 그 [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)를 가져오세요.
1. [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 및 [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)를 사용하여 문서 제목과 언어를 설정하세요.
1. [CreateHeaderElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)와 [CreateParagraphElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)를 사용하여 제목과 문단을 생성하세요.
1. 해당 제목과 문단의 텍스트를 설정하고, [AppendChild()](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/element/)를 사용하여 [get_RootElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)에 연결합니다.
1. 문서를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void CreateTaggedPdfDocumentSimple(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    auto rootElement = taggedContent->get_RootElement();

    taggedContent->SetTitle(u"Tagged Pdf Document");
    taggedContent->SetLanguage(u"en-US");

    auto mainHeader = taggedContent->CreateHeaderElement();
    mainHeader->SetText(u"Main Header");

    auto paragraphElement = taggedContent->CreateParagraphElement();
    paragraphElement->SetText(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aenean nec lectus ac sem faucibus imperdiet. Sed ut erat ac magna ullamcorper hendrerit. Cras pellentesque libero semper, gravida magna sed, luctus leo.");

    rootElement->AppendChild(mainHeader, true);
    rootElement->AppendChild(paragraphElement, true);
    document->Save(outputFile);
}
```

## 인라인 인용이 포함된 태그된 PDF를 생성합니다

문단 내부에서 여러 줄과 강조된 인용을 결합합니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/)를 사용하여 그 [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)를 가져오세요.
1. [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 및 [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)를 사용하여 문서 제목과 언어를 설정하세요.
1. 1단계 헤딩과 문단을 생성하세요.
1. 문단 글꼴과 여백을 설정하세요.
1. 인라인 스팬과 인용문을 [CreateSpanElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 및 [CreateQuoteElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)로 생성하세요.
1. 인용문에 [StructureTextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/structuretextstate/)를 통해 굵게 및 기울임꼴 서식을 적용하세요.
1. 인라인 요소를 문단에 추가한 후, 제목과 문단을 루트에 추가하세요.
1. 문서를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/ILSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureTextState.h>
#include <Aspose.PDF.Cpp/Tagged/PositionSettings.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;
using namespace Aspose::Pdf::Text;

void CreateTaggedPdfDocumentAdv(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    auto rootElement = taggedContent->get_RootElement();

    taggedContent->SetTitle(u"Tagged Pdf Document");
    taggedContent->SetLanguage(u"en-US");

    auto header1 = taggedContent->CreateHeaderElement(1);
    header1->SetText(u"Header Level 1");

    auto paragraphWithQuotes = taggedContent->CreateParagraphElement();
    paragraphWithQuotes->get_StructureTextState()->set_Font(FontRepository::FindFont(u"Arial"));

    auto positionSettings = MakeObject<PositionSettings>();
    positionSettings->set_Margin(MakeObject<MarginInfo>(10, 5, 10, 5));
    paragraphWithQuotes->AdjustPosition(positionSettings);

    auto spanElement1 = taggedContent->CreateSpanElement();
    spanElement1->SetText(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aenean nec lectus ac sem faucibus imperdiet. Sed ut erat ac magna ullamcorper hendrerit. ");

    auto quoteElement = taggedContent->CreateQuoteElement();
    quoteElement->SetText(u"Sed vulputate, quam sed lacinia luctus, ipsum nibh fringilla purus.");
    quoteElement->get_StructureTextState()->set_FontStyle(FontStyles::Bold | FontStyles::Italic);

    auto spanElement2 = taggedContent->CreateSpanElement();
    spanElement2->SetText(u" Sed non consectetur elit.");

    paragraphWithQuotes->AppendChild(spanElement1, true);
    paragraphWithQuotes->AppendChild(quoteElement, true);
    paragraphWithQuotes->AppendChild(spanElement2, true);

    rootElement->AppendChild(header1, true);
    rootElement->AppendChild(paragraphWithQuotes, true);
    document->Save(outputFile);
}
```

## 문서 및 요소 언어 설정

문서 메타데이터를 정의하고 다국어 문단 각각의 언어를 식별합니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/)를 사용하여 그 [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)를 가져오세요.
1. [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 및 [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)를 사용하여 문서 제목과 언어를 설정하세요.
1. 1단계 제목을 생성하세요.
1. 영어, 독일어, 프랑스어, 스페인어 텍스트가 포함된 문단을 생성하세요.
1. 각각의 [StructureElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/structureelement/)에 언어를 설정한 후 루트에 추가하세요.
1. 문서를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void SetLanguageAndTitle(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    taggedContent->SetTitle(u"Example Tagged Document");
    taggedContent->SetLanguage(u"en-US");

    auto header = taggedContent->CreateHeaderElement(1);
    header->SetText(u"Phrase on different languages");
    taggedContent->get_RootElement()->AppendChild(header, true);

    {
        auto paragraph = taggedContent->CreateParagraphElement();
        paragraph->SetText(u"Hello, World!");
        paragraph->set_Language(u"en-US");
        taggedContent->get_RootElement()->AppendChild(paragraph, true);
    }
    {
        auto paragraph = taggedContent->CreateParagraphElement();
        paragraph->SetText(u"Hallo Welt!");
        paragraph->set_Language(u"de-DE");
        taggedContent->get_RootElement()->AppendChild(paragraph, true);
    }
    {
        auto paragraph = taggedContent->CreateParagraphElement();
        paragraph->SetText(u"Bonjour le monde!");
        paragraph->set_Language(u"fr-FR");
        taggedContent->get_RootElement()->AppendChild(paragraph, true);
    }
    {
        auto paragraph = taggedContent->CreateParagraphElement();
        paragraph->SetText(u"Hola Mundo!");
        paragraph->set_Language(u"es-ES");
        taggedContent->get_RootElement()->AppendChild(paragraph, true);
    }

    document->Save(outputFile);
}
```

## 태그화된 텍스트에 스타일 적용

태그가 적용된 문단에 글꼴 크기, 색상 및 글꼴 스타일을 적용합니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/)를 사용하여 그 [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)를 가져오세요.
1. [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 및 [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)를 사용하여 문서 제목과 언어를 설정하세요.
1. 단락 생성 후 루트에 추가.
1. [StructureTextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/structuretextstate/)를 18포인트 빨간색 기울임꼴 텍스트로 설정하세요.
1. 단락 텍스트를 설정하세요.
1. 문서를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp

#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureTextState.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>

using namespace Aspose::Pdf::Text;
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void AddStyle(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();

    taggedContent->SetTitle(u"Tagged Pdf Document");
    taggedContent->SetLanguage(u"en-US");

    auto paragraphElement = taggedContent->CreateParagraphElement();
    taggedContent->get_RootElement()->AppendChild(paragraphElement, true);

    paragraphElement->get_StructureTextState()->set_FontSize(18.0f);
    paragraphElement->get_StructureTextState()->set_ForegroundColor(Color::get_Red());
    paragraphElement->get_StructureTextState()->set_FontStyle(FontStyles::Italic);
    paragraphElement->SetText(u"Red italic text.");

    document->Save(outputFile);
}
```

## 태그가 지정된 단락을 위치시킵니다

PositionSettings을 통해 단락 여백 및 레이아웃 플래그를 조정합니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/)를 사용하여 그 [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)를 가져오세요.
1. [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 및 [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)를 사용하여 문서 제목과 언어를 설정하세요.
1. 단락을 생성하고 텍스트를 설정한 후 루트에 추가하세요.
1. PositionSettings를 생성하여 여백, 정렬 및 판형(flags)을 구성하세요.
1. AdjustPosition()을 사용하여 위치 설정을 적용하세요.
1. 문서를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>
#include <Aspose.PDF.Cpp/Tagged/PositionSettings.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void AdjustPosition(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();

    taggedContent->SetTitle(u"Tagged Pdf Document");
    taggedContent->SetLanguage(u"en-US");

    auto paragraph = taggedContent->CreateParagraphElement();
    taggedContent->get_RootElement()->AppendChild(paragraph, true);
    paragraph->SetText(u"Text.");

    auto positionSettings = MakeObject<PositionSettings>();
    auto marginInfo = MakeObject<MarginInfo>();
    marginInfo->set_Left(300);
    marginInfo->set_Top(20);
    marginInfo->set_Right(0);
    marginInfo->set_Bottom(0);
    positionSettings->set_Margin(marginInfo);
    positionSettings->set_HorizontalAlignment(HorizontalAlignment::None);
    positionSettings->set_VerticalAlignment(VerticalAlignment::None);
    positionSettings->set_IsFirstParagraphInColumn(false);
    positionSettings->set_IsKeptWithNext(false);
    positionSettings->set_IsInNewPage(false);
    positionSettings->set_IsInLineParagraph(false);
    paragraph->AdjustPosition(positionSettings);

    document->Save(outputFile);
}
```

## 태그가 지정된 그림을 추가합니다

대체 설명, 제목 및 사용자 정의 태그를 포함한 이미지를 삽입합니다.

기존 이미지 파일을 제공합니다. 예제 설명은 플레이스홀더이므로, 실제 이미지에 맞는 설명으로 바꾸세요.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/)를 사용하여 그 [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)를 가져오세요.
1. [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 및 [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)를 사용하여 문서 제목과 언어를 설정하세요.
1. [CreateFigureElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)를 사용하여 [FigureElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/figureelement/)를 생성하고 루트에 추가하세요.
1. 대체 텍스트, 제목 및 사용자 정의 태그를 설정하세요.
1. SetImage()을 사용하여 imageFile에서 이미지를 로드합니다.
1. 이미지 여백을 설정하고 AdjustPosition()을 적용하세요.
1. 문서를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/IllustrationElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>
#include <Aspose.PDF.Cpp/Tagged/PositionSettings.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void IllustrateStructureElements(System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();

    taggedContent->SetTitle(u"Tagged Pdf Document");
    taggedContent->SetLanguage(u"en-US");

    auto figure1 = taggedContent->CreateFigureElement();
    taggedContent->get_RootElement()->AppendChild(figure1, true);
    figure1->set_AlternativeText(u"Figure One");
    figure1->set_Title(u"Image 1");
    figure1->SetTag(u"Fig1");
    figure1->SetImage(imageFile, 300);

    auto positionSettings = MakeObject<PositionSettings>();
    auto marginInfo = MakeObject<MarginInfo>();
    marginInfo->set_Left(50);
    marginInfo->set_Top(20);
    positionSettings->set_Margin(marginInfo);
    figure1->AdjustPosition(positionSettings);

    document->Save(outputFile);
}
```

## 서명 폼 필드에 태그 지정

서명 필드를 구조 트리의 폼 요소와 연관시킵니다.

이 예제는 서명 필드를 생성하지만 문서에 서명하지는 않습니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/)를 사용하여 그 [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)를 가져오세요.
1. 페이지를 추가하고 사각형 내에 [SignatureField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/)를 생성하세요.
1. 해당 요소의 부분 이름 및 대체 이름을 설정하세요.
1. 필드를 문서 양식에 추가하세요.
1. [CreateFormElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)를 사용하여 서식 구조 요소를 생성하고 그 대체 텍스트를 설정하세요.
1. Tag()를 사용하여 필드와 요소를 연결하고, 해당 요소를 루트에 추가합니다.
1. 문서를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/SignatureField.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/IllustrationElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;
using namespace Aspose::Pdf::Forms;

void CreatePdfWithTaggedFormField(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto taggedContent = document->get_TaggedContent();
    auto rootElement = taggedContent->get_RootElement();

    auto signatureField = MakeObject<SignatureField>(page, MakeObject<Rectangle>(50, 50, 100, 100, true));
    signatureField->set_PartialName(u"Signature1");
    signatureField->set_AlternateName(u"signature 1");

    auto formFields = document->get_Form();
    formFields->Add(System::StaticCast<Field>(signatureField));

    auto form = taggedContent->CreateFormElement();
    form->set_AlternativeText(u"form 1");
    form->Tag(signatureField);
    rootElement->AppendChild(form, true);

    document->Save(outputFile);
}
```

## 태깅된 목차를 생성합니다

목차 항목을 문서 구조 내의 제목과 연결합니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/)를 사용하여 그 [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)를 가져오세요.
1. [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)로 문서 언어를 설정하세요.
1. 목차 페이지를 추가하고 TocInfo를 할당합니다.
1. [CreateTOCElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)를 사용하여 목차 구조 요소를 생성하고 루트에 추가하세요.
1. 콘텐츠 페이지와 1단계 머리글을 추가하세요.
1. [CreateTOCIElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)를 사용하여 목차 항목을 생성하고, 머리글 항목을 목차 페이지에 추가한 후 AddRef()로 머리글을 참조합니다.
1. 문서를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/TOCInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/GroupingElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void CreatePdfWithTocPage(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto content = document->get_TaggedContent();
    auto rootElement = content->get_RootElement();
    content->SetLanguage(u"en-US");

    auto tocPage = document->get_Pages()->Add();
    tocPage->set_TocInfo(MakeObject<TocInfo>());

    auto tocElement = content->CreateTOCElement();
    rootElement->AppendChild(tocElement, true);

    document->get_Pages()->Add();

    auto header = content->CreateHeaderElement(1);
    header->SetText(u"1. Header");
    rootElement->AppendChild(header, true);

    auto toci = content->CreateTOCIElement();
    tocElement->AppendChild(toci, true);
    header->AddEntryToTocPage(tocPage, toci);
    toci->AddRef(header);

    document->Save(outputFile);
}
```

## 중첩된 항목이 포함된 목차를 생성합니다

목차 제목을 머리글에 연결하고, 하위 머리글을 중첩 목록 항목으로 포함합니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/)를 사용하여 그 [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)를 가져오세요.
1. 문서 언어를 설정하고 제목이 표시되는 목차 페이지를 생성하세요.
1. 목차 요소를 생성하고 LinkTocPageTitleToHeaderElement()를 사용하여 페이지 제목을 헤더와 연결합니다.
1. 첫 번째 제목 및 해당 목차 항목을 추가하세요.
1. [CreateListElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 및 [CreateListLIElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)를 사용하여 하위 제목 항목 목록을 생성하세요.
1. 각 하위 제목을 목차 페이지에 추가하고 AddRef()를 사용하여 해당 항목을 연결합니다.
1. 목록을 첫 번째 목차 항목 뒤에 추가하고 두 번째 제목 및 해당 목차 항목을 추가하세요.
1. 문서를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/TOCInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/GroupingElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureTextState.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;
using namespace Aspose::Pdf::Text;

void CreatePdfWithTocPageAdvanced(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto content = document->get_TaggedContent();
    auto rootElement = content->get_RootElement();
    content->SetLanguage(u"en-US");

    auto tocPage = document->get_Pages()->Add();
    tocPage->set_TocInfo(MakeObject<TocInfo>());
    tocPage->get_TocInfo()->set_Title(MakeObject<TextFragment>(u"Table of Contents"));

    auto tocElement = content->CreateTOCElement();
    auto headerForTocPageTitle = content->CreateHeaderElement(1);
    tocElement->LinkTocPageTitleToHeaderElement(tocPage, headerForTocPageTitle);

    rootElement->AppendChild(headerForTocPageTitle, true);
    rootElement->AppendChild(tocElement, true);

    document->get_Pages()->Add();

    auto header = content->CreateHeaderElement(1);
    header->SetText(u"1. Header");
    rootElement->AppendChild(header, true);

    auto toci = content->CreateTOCIElement();
    tocElement->AppendChild(toci, true);
    header->AddEntryToTocPage(tocPage, toci);
    toci->AddRef(header);

    auto listElement = content->CreateListElement();
    for (int i = 1; i < 4; i++) {
        auto li = content->CreateListLIElement();
        listElement->AppendChild(li, true);

        auto subHeader = content->CreateHeaderElement(2);
        subHeader->get_StructureTextState()->set_FontSize(14.0f);
        subHeader->set_Language(u"en-US");
        subHeader->SetText(String::Format(u"1.{0} subheader ", i));
        subHeader->AddEntryToTocPage(tocPage, li);
        li->AddRef(subHeader);

        auto p = content->CreateParagraphElement();
        p->SetText(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit.");
        p->set_Language(u"en-US");

        rootElement->AppendChild(subHeader, true);
        rootElement->AppendChild(p, true);
    }
    toci->AppendChild(listElement, true);

    auto header2 = content->CreateHeaderElement(1);
    header2->SetText(u"2. Header");
    rootElement->AppendChild(header2, true);

    auto toci2 = content->CreateTOCIElement();
    tocElement->AppendChild(toci2, true);
    header2->AddEntryToTocPage(tocPage, toci2);
    toci2->AddRef(header2);

    document->Save(outputFile);
}
```

## 자동 태깅 기능을 사용하여 PDF/UA로 변환합니다

기존 PDF를 PDF/UA-1로 변환할 때 자동 태그 생성을 활성화합니다.

예제는 ConvertErrorAction::Delete를 사용하며, 이는 변환할 수 없는 개체를 삭제할 수 있습니다. 변환 로그를 검토하고 출력 결과를 검증하십시오. 이 기능의 완료는 PDF/UA의 준수를 보장하지 않습니다.

1. 입력 파일 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 로그 파일, PDF_UA_1, 및 ConvertErrorAction::Delete를 사용하여 [PdfFormatConversionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformatconversionoptions/)를 생성하세요.
1. [AutoTaggingSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf/autotaggingsettings/)를 생성하고 자동 태깅을 활성화한 후 자동 제목 인식을 선택하세요.
1. 태깅 설정을 변환 옵션에 할당합니다.
1. [Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/)를 호출하고 결과를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/AutoTaggingSettings.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/PdfFormatConversionOptions.h>
#include <Aspose.PDF.Cpp/PdfToMarkdown/MarkdownOptions/HeadingRecognitionStrategy.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void ConvertToPdfUaWithAutomaticTagging(System::String inputFile, System::String outputFile, System::String logFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto options = MakeObject<PdfFormatConversionOptions>(
    logFile, PdfFormat::PDF_UA_1, ConvertErrorAction::Delete);

    auto autoTaggingSettings = MakeObject<AutoTaggingSettings>();
    autoTaggingSettings->set_EnableAutoTagging(true);
    autoTaggingSettings->set_HeadingRecognitionStrategy(HeadingRecognitionStrategy::Auto);
    options->set_AutoTaggingSettings(autoTaggingSettings);

    document->Convert(options);
    document->Save(outputFile);
}
```

## 태깅된 PDF를 PDF/UA-1에 대해 유효성 검사합니다

입력 문서를 확인하고 유효성 검사 보고서를 로그 파일에 기록합니다.

결과가 거짓(false)이면 문서가 유효성 검사를 통과하지 못했다는 뜻입니다. 보고서를 작성하거나 함수를 완료했다고 해서 입력 내용이 준수된다는 의미는 아닙니다.

1. 입력 파일 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. logFile과 PdfFormat::PDF_UA_1을 인자로 하여 [Validate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 호출하세요.
1. 반환된 Boolean 결과를 출력하세요.
1. 검증 보고서를 검토하여 보고된 실패 사항이 있는지 확인합니다.

```cpp

#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void ValidateTaggedPdf(System::String inputFile, System::String logFile)
{
    auto document = MakeObject<Document>(inputFile);
    bool isValid = document->Validate(logFile, PdfFormat::PDF_UA_1);
    std::cout << "Is Valid: " << isValid << std::endl;
}
```
