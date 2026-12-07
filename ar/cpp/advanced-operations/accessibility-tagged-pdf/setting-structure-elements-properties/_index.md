---
title: تعيين خصائص عنصر بنية Tagged PDF في C++
linktitle: إعداد خصائص Structure Elements
type: docs
weight: 30
url: /ar/cpp/setting-structure-elements-properties/
description: قم بتعيين خصائص بنية PDF المهيكلة في C++، بما في ذلك النص، اللغة، الأوصاف البديلة، الروابط، الملاحظات، وأسماء العلامات المخصصة.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: قم بتكوين نص PDF المهيكلة، الروابط، وخصائص إمكانية الوصول في C++
Abstract: تعرّف على كيفية تعيين النص واللغة والأوصاف البديلة على عناصر بنية PDF المعلَّمة باستخدام Aspose.PDF for C++. كما تغطي الأمثلة العناصر span والروابط والملاحظات وأسماء العلامات المخصصة.
---

قم بتكوين المحتوى وبيانات التعريف الخاصة بإمكانية الوصول لعناصر هيكل PDF الموسومة باستخدام Aspose.PDF for C++. تغطي هذه الصفحة العناوين والفقرات والقطاعات المتضمنة داخل النص والروابط والملاحظات والعلامات المخصصة.

## تعيين خصائص عنصر البنية المشتركة

أضف بيانات التعريف لإمكانية الوصول إلى عنوان متداخل داخل قسم.

1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) واحصل على [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) مع [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/).
1. اضبط عنوان المستند واللغة باستخدام [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) و [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. أنشئ قسم مع [CreateSectElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) وألحقه بالجذر.
1. أنشئ عنوانًا من المستوى الأول وأضفه إلى القسم.
1. اضبط نص العنوان.
1. اضبط العنوان واللغة والنص البديل والنص الموسع والنص الفعلي على [StructureElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/structureelement/).
1. احفظ المستند باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/GroupingElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void SetProperties(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    taggedContent->SetTitle(u"Tagged Pdf Document");
    taggedContent->SetLanguage(u"en-US");

    auto rootElement = taggedContent->get_RootElement();
    auto sectionElement = taggedContent->CreateSectElement();
    rootElement->AppendChild(sectionElement, true);

    auto headerElement = taggedContent->CreateHeaderElement(1);
    sectionElement->AppendChild(headerElement, true);
    headerElement->SetText(u"The Header");

    headerElement->set_Title(u"Title");
    headerElement->set_Language(u"en-US");
    headerElement->set_AlternativeText(u"Alternative Text");
    headerElement->set_ExpansionText(u"Expansion Text");
    headerElement->set_ActualText(u"Actual Text");

    document->Save(outputFile);
}
```

## إنشاء فقرة نصية

أضف فقرة موسومة بالنص إلى جذر المستند.

1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) واحصل على [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) مع [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/).
1. اضبط عنوان المستند واللغة باستخدام [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) و [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. أنشئ فقرة مع [CreateParagraphElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. اضبط نص الفقرة وإلحاقه بالجذر.
1. احفظ المستند باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void SetTextElements(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    taggedContent->SetTitle(u"Tagged Pdf Document");
    taggedContent->SetLanguage(u"en-US");

    auto paragraphElement = taggedContent->CreateParagraphElement();
    paragraphElement->SetText(u"Paragraph.");
    taggedContent->get_RootElement()->AppendChild(paragraphElement, true);

    document->Save(outputFile);
}
```

## إنشاء عناوين ونص كتلة

بناء عناوين بمستويات من واحد إلى ستة يليه فقرة.

1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) واحصل على [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) مع [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/).
1. اضبط عنوان المستند واللغة باستخدام [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) و [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. أنشئ عناوين للمستويات من 1 إلى 6 باستخدام [CreateHeaderElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. عيّن نص كل عنوان وألحقه بالجذر.
1. أنشئ فقرة، تعيين نصها، وإلحاقها بالجذر.
1. احفظ المستند باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void SetTextBlockElements(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    taggedContent->SetTitle(u"Tagged Pdf Document");
    taggedContent->SetLanguage(u"en-US");

    for (int level = 1; level <= 6; level++) {
        auto header = taggedContent->CreateHeaderElement(level);
        header->SetText(String::Format(u"H{0}. Header of Level {1}", level, level));
        taggedContent->get_RootElement()->AppendChild(header, true);
    }

    auto p = taggedContent->CreateParagraphElement();
    p->SetText(u"P. Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aenean nec lectus ac sem faucibus imperdiet.");
    taggedContent->get_RootElement()->AppendChild(p, true);

    document->Save(outputFile);
}
```

## إنشاء فواصل مضمنة

إنشاء عناوين وفقرات من عناصر span المضمنة.

1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) واحصل على [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) مع [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/).
1. اضبط عنوان المستند واللغة باستخدام [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) و [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. أنشئ عناوين على المستويات من 1 إلى 6.
1. أنشئ عنصرين span لكل عنوان مع [CreateSpanElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) وألحقها بالعنوان.
1. أنشئ فقرة وإلحاقها بالجذر.
1. أنشئ عشرة عناصر span، تعيين نصها، وإلحاقها بالفقرة.
1. احفظ المستند باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/ILSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void SetInlineElements(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    taggedContent->SetTitle(u"Tagged Pdf Document");
    taggedContent->SetLanguage(u"en-US");

    for (int level = 1; level <= 6; level++) {
        auto header = taggedContent->CreateHeaderElement(level);
        taggedContent->get_RootElement()->AppendChild(header, true);

        auto span1 = taggedContent->CreateSpanElement();
        span1->SetText(String::Format(u"H{0}. ", level));
        header->AppendChild(span1, true);

        auto span2 = taggedContent->CreateSpanElement();
        span2->SetText(String::Format(u"Level {0} Header", level));
        header->AppendChild(span2, true);
    }

    auto paragraphElement = taggedContent->CreateParagraphElement();
    paragraphElement->SetText(u"P. ");
    taggedContent->get_RootElement()->AppendChild(paragraphElement, true);

    for (int index = 1; index <= 10; index++) {
        auto span = taggedContent->CreateSpanElement();
        span->SetText(String::Format(u"Span {0}. ", index));
        paragraphElement->AppendChild(span, true);
    }

    document->Save(outputFile);
}
```

## إنشاء روابط نصية وصور

أضف روابط بأوصاف بديلة ورابط صورة مع خاصية التخطيط.

قدّم ملف صورة موجود. يتضمن المثال رابطًا نصيًا متعدد الأسطر.

1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) واحصل على [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) مع [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/).
1. اضبط عنوان المستند واللغة باستخدام [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) و [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. أنشئ فقرات وأضف [LinkElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/linkelement/) كائنات مع [CreateLinkElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. عيّن لكل رابط WebHyperlink، نص الرابط، ووصفًا بَدِيلًا.
1. أنشئ رابط آخر وتحميل صورة إلى [FigureElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/figureelement/).
1. حدد النص البديل للشكل.
1. أنشئ [StructureAttribute](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/structureattribute/) لوضع الكتلة وتعيينها إلى سمات تخطيط الارتباط.
1. أرفق الشكل إلى الرابط واضبط الوصف البديل للرابط.
1. احفظ المستند باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/WebHyperlink.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/AttributeName.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/ILSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/IllustrationElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureAttribute.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureAttributeCollection.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureAttributes.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void SetElements(System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    taggedContent->SetTitle(u"Link Elements Example");
    taggedContent->SetLanguage(u"en-US");

    for (int index = 1; index <= 4; index++) {
        auto paragraph = taggedContent->CreateParagraphElement();
        taggedContent->get_RootElement()->AppendChild(paragraph, true);

        auto link = taggedContent->CreateLinkElement();
        paragraph->AppendChild(link, true);
        link->set_Hyperlink(MakeObject<WebHyperlink>(u"http://google.com"));
        link->SetText(index == 4 ? u"The multiline link: Google Google Google Google" : u"Google");
        link->set_AlternateDescriptions(u"Link to Google");
    }

    auto paragraph = taggedContent->CreateParagraphElement();
    taggedContent->get_RootElement()->AppendChild(paragraph, true);

    auto link = taggedContent->CreateLinkElement();
    paragraph->AppendChild(link, true);
    link->set_Hyperlink(MakeObject<WebHyperlink>(u"http://google.com"));

    auto figure = taggedContent->CreateFigureElement();
    figure->SetImage(imageFile, 1200);
    figure->set_AlternativeText(u"Google icon");

    auto linkLayoutAttributes = link->get_Attributes()->GetAttributes(AttributeOwnerStandard::Layout());
    auto placementAttribute = MakeObject<StructureAttribute>(AttributeKey::Placement);
    placementAttribute->SetNameValue(AttributeName::Placement_Block);
    linkLayoutAttributes->SetAttribute(placementAttribute);

    link->AppendChild(figure, true);
    link->set_AlternateDescriptions(u"Link to Google");

    document->Save(outputFile);
}
```

## إنشاء فقرات من المقاطع

أضف العناصر المتداخلة إلى الفقرات لبناء محتوى النص الخاص بها.

على الرغم من أن اسم الدالة هو AddLinkElement، فإن هذا المثال ينشئ عناصر span. لا يقوم بإنشاء روابط تشعبية؛ انظر مثال الرابط السابق.

1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) واحصل على [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) مع [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/).
1. اضبط عنوان المستند واللغة باستخدام [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) و [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. أنشئ أربعة فقرات باستخدام [CreateParagraphElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. أنشئ عنصرين من نوع span لكل فقرة مع [CreateSpanElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. اضبط بادئة الفقرة ونص الـ span.
1. أضف كلا العنصرين span إلى الفقرة.
1. احفظ المستند باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/ILSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void AddLinkElement(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    taggedContent->SetTitle(u"Text Elements Example");
    taggedContent->SetLanguage(u"en-US");

    for (int paragraphIndex = 1; paragraphIndex <= 4; paragraphIndex++) {
        auto paragraph = taggedContent->CreateParagraphElement();
        taggedContent->get_RootElement()->AppendChild(paragraph, true);

        auto span1 = taggedContent->CreateSpanElement();
        span1->SetText(String::Format(u"Span_{0}1", paragraphIndex));
        auto span2 = taggedContent->CreateSpanElement();
        span2->SetText(String::Format(u" and Span_{0}2.", paragraphIndex));

        paragraph->SetText(u"Paragraph with ");
        paragraph->AppendChild(span1, true);
        paragraph->AppendChild(span2, true);
    }

    document->Save(outputFile);
}
```

## إضافة ملاحظات مع معرفات

إنشاء عناصر ملاحظة بمعرفات تُولد تلقائيًا ومعرفات صريحة

1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) واحصل على [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) مع [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/).
1. اضبط عنوان المستند واللغة باستخدام [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) و [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. أنشئ فقرة وإلحاقها بالجذر.
1. أنشئ ثلاث ملاحظات مع [CreateNoteElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) وإلحاقها بالفقرة.
1. عيّن نص الملاحظة.
1. احتفظ بالمعرف المُولَّد للملاحظة الأولى وقم بتعيين معرفات صريحة للملاحظات الأخرى باستخدام [SetId()](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/structureelement/).
1. احفظ المستند باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/ILSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void SetNoteElement(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    taggedContent->SetTitle(u"Sample of Note Elements");
    taggedContent->SetLanguage(u"en-US");

    auto paragraph = taggedContent->CreateParagraphElement();
    taggedContent->get_RootElement()->AppendChild(paragraph, true);

    auto note1 = taggedContent->CreateNoteElement();
    paragraph->AppendChild(note1, true);
    note1->SetText(u"Note with auto generate ID. ");

    auto note2 = taggedContent->CreateNoteElement();
    paragraph->AppendChild(note2, true);
    note2->SetText(u"Note with ID = 'note_002'. ");
    note2->SetId(u"note_002");

    auto note3 = taggedContent->CreateNoteElement();
    paragraph->AppendChild(note3, true);
    note3->SetText(u"Note with ID = 'note_003'. ");
    note3->SetId(u"note_003");

    document->Save(outputFile);
}
```

## تعيين أسماء العلامات المخصصة

تعيين علامات مخصصة للفقرات وعناصر span داخل القسم.

1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) واحصل على [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) مع [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/).
1. اضبط عنوان المستند واللغة باستخدام [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) و [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. أنشئ قسم مع [CreateSectElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) وألحقه بالجذر.
1. أنشئ عناصر الفقرة وعناصر span وتعيين نصها.
1. عيّن أسماء مخصصة للعينات باستخدام [SetTag()](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/structureelement/).
1. أضف كل span إلى الفقرة الخاصة به وكل فقرة إلى القسم.
1. احفظ المستند باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/GroupingElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/ILSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void SetTagName(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    taggedContent->SetTitle(u"Tagged Pdf Document");
    taggedContent->SetLanguage(u"en-US");

    auto sectionElement = taggedContent->CreateSectElement();
    taggedContent->get_RootElement()->AppendChild(sectionElement, true);

    const String paragraphTags[] = {u"P1", u"Para", u"Para", u"Paragraph"};
    const String spanTags[] = {u"SPAN", u"Sp", u"Sp", u"TheSpan"};

    for (int index = 0; index < 4; index++) {
        auto paragraph = taggedContent->CreateParagraphElement();
        paragraph->SetText(String::Format(u"P{0}. ", index + 1));
        paragraph->SetTag(paragraphTags[index]);

        auto span = taggedContent->CreateSpanElement();
        span->SetText(String::Format(u"Span {0}.", index + 1));
        span->SetTag(spanTags[index]);

        paragraph->AppendChild(span, true);
        sectionElement->AppendChild(paragraph, true);
    }

    document->Save(outputFile);
}
```
