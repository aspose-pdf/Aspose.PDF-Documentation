---
title: الحصول على علامات PDF وتحديثها وتوسيعها في C++
linktitle: الحصول على علامة مرجعية وتحديثها وتوسيعها
type: docs
weight: 20
url: /ar/cpp/get-update-and-expand-bookmark/
description: قراءة عناوين العلامات المرجعية، الأنماط، وأرقام الصفحات، تحديث علامة مرجعية فرعية، وتوسيع المخططات ذات المستوى الأعلى باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: فحص أهداف مخطط PDF وتحديث عرض العلامة المرجعية في C++
Abstract: قراءة خصائص الإشارة المرجعية وأرقام صفحات الوجهة باستخدام Aspose.PDF for C++. كما تقوم الأمثلة أيضًا بتحديث الإشارة المرجعية الفرعية الأولى وتكوين المستند لعرض المخططات العلوية الموسعة.
---

استخدم هذه الأمثلة لتفقد خصائص المخطط أو لتغيير الإشارات المرجعية الموجودة. يتطلب مثال التحديث مدخلاً أوليًا من المستوى الأعلى يحتوي على فرع واحد على الأقل.

قم بتهيئة مجموعة تطوير برامج Aspose.PDF for C++ وإنشاء دليل الإخراج قبل تشغيل الأمثلة التي تحفظ ملفًا. تحتفظ المقاطع البرمجية بملفات التضمين الأصلية، ومعاملات الدالة، والإحداثيات، وإعدادات الإجراء، مع حذف رأس مشغل المشروع.

## قراءة الإشارات المرجعية على المستوى الأعلى

طباعة عنوان كل إشارة مرجعية على المستوى الأعلى، وعلم الإمالة، وعلم الخط العريض، واللون.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. مرّ على القيم ذات القاعدة الواحدة [OutlineCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/) الفهارس.
1. اقرأ وطباعة [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) خصائص العنوان والنمط.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetBookmarks(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 1; i <= document->get_Outlines()->get_Count(); i++) {
        auto outlineItem = document->get_Outlines()->idx_get(i);
        std::cout << outlineItem->get_Title() << std::endl;
        std::cout << outlineItem->get_Italic() << std::endl;
        std::cout << outlineItem->get_Bold() << std::endl;
        std::cout << outlineItem->get_Color().ToString() << std::endl;
    }
}
```

## قراءة العلامات الفرعية

طباعة خصائص الإشارة المرجعية العليا والخصائص نفسها لأبنائها المباشرين. المثال لا يتعمق إلى مستويات أعمق.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. مرّ على المستند [Outlines](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_outlines/).
1. اقرأ كل [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) وطباعة عنوانه والنمط.
1. قُم بتعداد الأطفال الفوريين للعنصر وطباعة خصائصهم.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/Bookmarks.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetChildBookmarks(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 1; i <= document->get_Outlines()->get_Count(); i++) {
        auto outlineItem = document->get_Outlines()->idx_get(i);
        std::cout << outlineItem->get_Title() << std::endl;
        std::cout << outlineItem->get_Italic() << std::endl;
        std::cout << outlineItem->get_Bold() << std::endl;
        std::cout << outlineItem->get_Color().ToString() << std::endl;
        int count = outlineItem->get_Count();
        if (count > 0) {
            std::cout << "Child Bookmarks" << std::endl;
            for (int j = 1; j <= outlineItem->get_Count(); j++) {
                auto childOutlineItem = outlineItem->idx_get(j);
                std::cout << childOutlineItem->get_Title() << std::endl;
                std::cout << childOutlineItem->get_Italic() << std::endl;
                std::cout << childOutlineItem->get_Bold() << std::endl;
                std::cout << childOutlineItem->get_Color().ToString() << std::endl;
            }
        }
    }
}
```

## قراءة أرقام صفحات العلامة المرجعية

استخدم PdfBookmarkEditor لاستخراج العلامات المرجعية وطباعة العنوان والصفحة المستهدفة والإجراء. يتم بناء المسافة البادئة من مستوى كل علامة مرجعية.

1. أنشئ [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/) وربط ملف PDF الإدخال.
1. استدعِ [ExtractBookmarks()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/extractbookmarks/).
1. اقرأ كل [Bookmark](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/bookmark/) المستوى، العنوان، رقم الصفحة، والإجراء وطباعتها.
1. أغلق [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Facades/Bookmark.h>
#include <Aspose.PDF.Cpp/Facades/Bookmarks.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfBookmarkEditor.h>
#include <Aspose.PDF.Cpp/Page.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetBookmarkPageNumber(System::String inputFile)
{
    auto bookmarkEditor = MakeObject<PdfBookmarkEditor>();

    bookmarkEditor->BindPdf(inputFile);
    for (const auto& bookmark : bookmarkEditor->ExtractBookmarks()) {
        String levelSeparator = u"";
        for (int i = 0; i < bookmark->get_Level(); i++) {
            levelSeparator += u"----";
        }

        std::cout << levelSeparator << " Title: " << bookmark->get_Title() << std::endl;
        std::cout << levelSeparator << " Page Number: " << bookmark->get_PageNumber() << std::endl;
        std::cout << levelSeparator << " Page Action: " << bookmark->get_Action() << std::endl;
    }

    bookmarkEditor->Close();
}
```

## تحديث إشارة مرجعية فرعية

حدد العنصر الفرعي الأول للعلامة المرجعية الأولى على المستوى العلوي، وأعد تسميته إلى "مخطط محدث"، ومكّن النص العريض والمائل. يجب أن يحتوي الإدخال على تلك التسلسل الهرمي.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. احصل على الأول [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) من شجرة مخطط الوثيقة.
1. حدد العنصر الفرعي الأول له باستخدام [idx_get()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/idx_get/).
1. اضبط عنوان العنصر الفرعي، وعلم الإمالة، وعلم الغامق.
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void UpdateBookmarks(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto outline = document->get_Outlines()->idx_get(1);
    auto childOutline = outline->idx_get(1);
    childOutline->set_Title(u"Updated Outline");
    childOutline->set_Italic(true);
    childOutline->set_Bold(true);

    document->Save(outputFile);
}
```

## توسيع العلامات المرجعية من المستوى الأعلى

قم بتعيين وضع صفحة المستند إلى UseOutlines وضع علامة فتح على كل إشارة مرجعية من المستوى العلوي. لا يقوم المثال بتعيين Open بشكل متكرر على كل سليل.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. اضبط [Document::set_PageMode()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/set_pagemode/) إلى UseOutlines.
1. مرّ على المستوى الأعلى [OutlineCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/).
1. اضبط [OutlineItemCollection::set_Open()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/set_open/) إلى true لكل عنصر.
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/DOM/PageMode.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExpandedBookmarks(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->set_PageMode(PageMode::UseOutlines);
    for (int i = 1; i <= document->get_Outlines()->get_Count(); i++) {
        auto item = document->get_Outlines()->idx_get(i);
        item->set_Open(true);
    }
    document->Save(outputFile);
}
```
