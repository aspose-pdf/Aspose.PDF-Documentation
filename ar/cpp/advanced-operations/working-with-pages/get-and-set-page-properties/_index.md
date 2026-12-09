---
title: فحص خصائص صفحات PDF في C++
linktitle: الحصول على وضبط خصائص الصفحة
type: docs
weight: 70
url: /ar/cpp/get-and-set-page-properties/
description: فحص عدد الصفحات، صناديق الصفحات، الدوران، وأنواع الألوان، وحساب عدد صفحات المستند المُولد قبل الحفظ باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: قراءة صناديق صفحات PDF، الدوران، الأعداد، والألوان في C++
Abstract: تعلم كيفية فحص صناديق الصفحة، والدوران، وعدد الصفحات، وأنواع الألوان باستخدام Aspose.PDF for C++. كما تحسب الأمثلة عدد الصفحات للمستند المُنشأ قبل الحفظ.
---

فحص عدد الصفحات، صناديق الصفحات، الدوران، وأنواع الألوان، وحساب عدد صفحات المستند المُولد قبل الحفظ باستخدام Aspose.PDF for C++.

## فحص صناديق الصفحة والدوران

يستخدم المثال ربطات هيكلية C++17. للحصول على تغييرات في خصائص الصفحة، راجع أدلة حجم الصفحة والقص والدوران في هذا القسم.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. حدد الأول [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. اقرأ ArtBox، BleedBox، CropBox، MediaBox، TrimBox، و Rect.
1. اطبع كل [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) الحجم والإحداثيات.
1. اطبع رقم الصفحة والدوران.

```cpp
#include <iostream>
#include <utility>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageProperties(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    const std::pair<const char*, SharedPtr<Rectangle>> boxes[] = {
        {"ArtBox", page->get_ArtBox()},
        {"BleedBox", page->get_BleedBox()},
        {"CropBox", page->get_CropBox()},
        {"MediaBox", page->get_MediaBox()},
        {"TrimBox", page->get_TrimBox()},
        {"Rect", page->get_Rect()},
    };
    for (const auto& [name, box] : boxes) {
        std::cout << name << " : Height=" << box->get_Height()
        << ",Width=" << box->get_Width()
        << ",LLX=" << box->get_LLX() << ",LLY=" << box->get_LLY()
        << ",URX=" << box->get_URX() << ",URY=" << box->get_URY() << std::endl;
    }
    std::cout << "Page Number : " << page->get_Number() << std::endl;
    std::cout << "Rotate : " << static_cast<int>(page->get_Rotate()) << std::endl;
}
```

## قراءة عدد الصفحات

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. اقرأ العدد من [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. اطبع عدد الصفحات.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageCount(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);

    std::cout << "Page Count: " << document->get_Pages()->get_Count() << std::endl;
}
```

## احسب عدد الصفحات قبل الحفظ

هذا ينشئ مستندًا في الذاكرة ولا يتطلب ملف PDF مدخل أو حفظ ملف إخراج.

1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وأضف صفحة.
1. أضف 300 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) فقرات.
1. استدعِ [ProcessParagraphs()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/processparagraphs/) لتنسيق المحتوى الذي تم إنشاؤه.
1. اقرأ وطباعة [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) عدد.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void GetPageCountWithoutSaving()
{
    auto document = MakeObject<Document>();

    auto page = document->get_Pages()->Add();
    for (int i = 0; i < 300; i++) {
        page->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Pages count test"));
    }
    document->ProcessParagraphs();
    std::cout << "Number of pages in document = " << document->get_Pages()->get_Count() << std::endl;
}
```

## فحص أنواع ألوان الصفحة

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. مرّ على كل [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. اقرأ ColorType وقارنه بالـ [ColorType](https://reference.aspose.com/pdf/cpp/aspose.pdf/colortype/) التعداد.
1. اطبع التصنيف لكل صفحة.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/ColorType.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageColorType(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int pageNumber = 1; pageNumber <= document->get_Pages()->get_Count(); ++pageNumber) {
        auto colorType = document->get_Pages()->idx_get(pageNumber)->get_ColorType();
        const char* description = "undefined";
        switch (colorType) {
            case ColorType::BlackAndWhite: description = "Black and white"; break;
            case ColorType::Grayscale: description = "Gray Scale"; break;
            case ColorType::Rgb: description = "RGB"; break;
            case ColorType::Undefined: break;
        }
        std::cout << "Page # " << pageNumber << " is " << description << "." << std::endl;
    }
}
```
