---
title: فحص محتوى PDF الموصَّم في C++
linktitle: استخراج المحتوى الموصَّم
type: docs
weight: 20
url: /ar/cpp/extract-tagged-content-from-tagged-pdfs/
description: الوصول إلى محتوى PDF الموصَّم في C++، فحص جذور الهيكل والعناصر الفرعية، وتحديث بيانات التعريف الخاصة بإمكانية الوصول.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: فحص جذور هيكل PDF وتحديث المحتوى الموصَّم في C++
Abstract: تعلم كيفية الوصول إلى حاوية المحتوى المعلم وجذور البنية المنطقية باستخدام Aspose.PDF for C++. افحص العناصر الفرعية وقم بتحديث محتواها وبيانات التعريف الخاصة بإمكانية الوصول.
---

الوصول إلى حاوية المحتوى المعلم وفحص البنية المنطقية لمستندات PDF باستخدام Aspose.PDF for C++. تُظهر الأمثلة تهيئة بيانات التعريف، والوصول إلى جذر البنية، وفحص وتعديل العناصر الفرعية.

## احصل على حاوية المحتوى المعلم

الوصول إلى المحتوى المعلم وتحديد بيانات التعريف للمستند.

هذا المثال ينشئ مستندًا جديدًا؛ لا يستخرج النص من ملف PDF موجود.

1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) واحصل على [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) مع [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/).
1. اضبط عنوان المستند واللغة باستخدام [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) و [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. احفظ المستند باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void GetTaggedContent(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    taggedContent->SetTitle(u"Simple Tagged Pdf Document");
    taggedContent->SetLanguage(u"en-US");
    document->Save(outputFile);
}
```

## الوصول إلى جذور الهيكل

استرجع جذر شجرة البنية وعنصر جذر الوثيقة.

1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) واحصل على [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) مع [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/).
1. اضبط عنوان المستند واللغة باستخدام [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) و [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. احصل على جذر شجرة البنية باستخدام [get_StructTreeRootElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. احصل على جذر الوثيقة باستخدام [get_RootElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. اطبع تمثيلات السلاسل النصية للجذرين.
1. احفظ المستند باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/Element.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/ElementList.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructTreeRootElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void GetRootStructure(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    taggedContent->SetTitle(u"Tagged Pdf Document");
    taggedContent->SetLanguage(u"en-US");

    std::cout << "StructTreeRootElement: " << taggedContent->get_StructTreeRootElement()->ToString() << std::endl;
    std::cout << "RootElement: " << taggedContent->get_RootElement()->ToString() << std::endl;

    document->Save(outputFile);
}
```

## فحص وتحديث العناصر الفرعية

قراءة خصائص إمكانية الوصول من شجرة بنية موجودة وتحديث العناصر المتداخلة.

يفترض المثال أن الجذر يحتوي على عنصر فرعي في الفهرس 1. قم بفحص بنية الإدخال قبل تطبيق نفس الفهرسة على مستند آخر.

1. افتح PDF المدخل المميّز كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وحصل على [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. اقرأ أبناء جذر شجرة الهيكل باستخدام [get_ChildElements()](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/element/).
1. حوّل كل طفل قابل للتطبيق إلى [StructureElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/structureelement/) و طباعة عنوانه، اللغة، النص الفعلي، نص التوسيع، والنص البديل.
1. حدد العنصر الفرعي الجذر عند الفهرس 1 وتكرار عبر أطفاله.
1. حدّث بيانات التعريف لكل عنصر فرعي قابل للتطبيق.
1. احفظ المستند باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/Element.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/ElementList.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructTreeRootElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void AccessChildElements(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto taggedContent = document->get_TaggedContent();

    auto elementList = taggedContent->get_StructTreeRootElement()->get_ChildElements();
    for (const auto& element : elementList) {
        if (auto structureElement = System::ExplicitCast<StructureElement>(element)) {
            std::cout << "StructureElement properties - "
            << "title: " << structureElement->get_Title()
            << ", language: " << structureElement->get_Language()
            << ", actual_text: " << structureElement->get_ActualText()
            << ", expansion_text: " << structureElement->get_ExpansionText()
            << ", alternative_text: " << structureElement->get_AlternativeText() << std::endl;
        }
    }

    auto firstChild = taggedContent->get_RootElement()->get_ChildElements()->idx_get(1);
    for (const auto& element : firstChild->get_ChildElements()) {
        if (auto structureElement = System::ExplicitCast<StructureElement>(element)) {
            structureElement->set_Title(u"title");
            structureElement->set_Language(u"fr-FR");
            structureElement->set_ActualText(u"actual text");
            structureElement->set_ExpansionText(u"exp");
            structureElement->set_AlternativeText(u"alt");
        }
    }

    document->Save(outputFile);
}
```
