---
title: إنشاء ملف PDF يحتوي على صور، نص، وجدول في C\u002B\u002B
linktitle: إنشاء ملف PDF معقّد
type: docs
weight: 30
url: /ar/cpp/complex-pdf-example/
description: إنشاء ملف PDF يحتوي على صورة وعنوان وفقرة مُنسّقة، وجدول من عمودين باستخدام Aspose.PDF for C\u002B\u002B.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: دمج الصور، النص المنسّق، والجداول في ملف PDF بلغة C\u002B\u002B
Abstract: إنشاء ملف PDF يحتوي على صورة، عنوان مركّز، نص وصفي، وجدول زمني منسق باستخدام Aspose.PDF for C\u002B\u002B. يوضح المثال ضبط حدود الجدول، مساحة الخلايا، ألوان العناوين، وعشرة صفوف من أوقات المغادرة النموذجية.
---

تجمع الدالة ComplexExample صورةً وعنوانًا ونصًا وصفيًا وجدولًا من عمودين في ملف PDF جديد. عنوان العبّارة وأوقات المغادرة هي محتوى توضيحي.

قم بتكوين Aspose.PDF for C++ SDK وجعل خطوط Arial و Times New Roman و Helvetica متاحة. قدم مسار صورة كـ imageFile ومسار PDF قابل للكتابة كـ outputFile.

## إنشاء محتوى المستند

1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وأضف صفحة مع [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. أضف imageFile مع [Page::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addimage/) باستخدام الـ [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) (20, 730, 120, 830).
1. أنشئ عنوان [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) مع Arial بحجم 24 نقطة، محاذاة مركزية، وموقع المصدر (130, 720).
1. أضف العنوان إلى الصفحة [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) مجموعة.
1. أنشئ الوصف [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) مع Times New Roman بحجم 14 نقطة ومحاذاة إلى اليسار، ثم أضفه إلى الصفحة.
1. أنشئ [Table](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) مع عمودين، كل منهما بعرض 200 وحدة.
1. اضبط حدود الجدول والخلية باستخدام [BorderInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/), مع الحشو [MarginInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/margininfo/), والخط الافتراضي للخلية عبر [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/).
1. أضف صف العنوان عبر [Rows::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/rows/add/) مع خلايا Departs City و Departs Island، خلفيات رمادية، ونص WhiteSmoke.
1. أضف عشر صفوف بيانات عبر [Rows](https://reference.aspose.com/pdf/cpp/aspose.pdf/rows/) و [Cells](https://reference.aspose.com/pdf/cpp/aspose.pdf/cells/), يبدأ عند 06:00 ويتقدم 30 دقيقة بعد كل خلية.
1. أضف الجدول إلى الصفحة [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) مجموعة.
1. احفظ PDF باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/Position.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ComplexExample(String imageFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->AddImage(imageFile, MakeObject<Rectangle>(20, 730, 120, 830));
    auto header = MakeObject<TextFragment>(u"New ferry routes in Fall 2029");
    header->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
    header->get_TextState()->set_FontSize(24);
    header->set_HorizontalAlignment(HorizontalAlignment::Center);
    header->set_Position(MakeObject<Position>(130, 720));
    page->get_Paragraphs()->Add(header);
    auto description = MakeObject<TextFragment>(u"Visitors must buy tickets online and tickets are limited to 5,000 per day. "
        u"Ferry service is operating at half capacity and on a reduced schedule. Expect lineups.");
    description->get_TextState()->set_Font(FontRepository::FindFont(u"Times New Roman"));
    description->get_TextState()->set_FontSize(14);
    description->set_HorizontalAlignment(HorizontalAlignment::Left);
    page->get_Paragraphs()->Add(description);
    auto table = MakeObject<Table>();
    table->set_ColumnWidths(u"200 200");
    table->set_Border(MakeObject<BorderInfo>(BorderSide::Box, 1.0f, Color::get_DarkSlateGray()));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::Box, 0.5f, Color::get_Black()));
    table->set_DefaultCellPadding(MakeObject<MarginInfo>(4.5, 4.5, 4.5, 4.5));
    table->get_Margin()->set_Bottom(10);
    table->get_DefaultCellTextState()->set_Font(FontRepository::FindFont(u"Helvetica"));
    auto row = table->get_Rows()->Add();
    for (const auto& title : {u"Departs City", u"Departs Island"}) {
        auto cell = row->get_Cells()->Add(title);
        cell->set_BackgroundColor(Color::get_Gray());
        cell->get_DefaultCellTextState()->set_ForegroundColor(Color::get_WhiteSmoke());
    }
    int minutes = 6 * 60;
    for (int index = 0; index < 10; ++index) {
        row = table->get_Rows()->Add();
        for (int column = 0; column < 2; ++column, minutes += 30) {
            row->get_Cells()->Add(String::Format(u"{0:D2}:{1:D2}", minutes / 60, minutes % 60));
        }
    }
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

بعد تشغيل ComplexExample(imageFile, outputFile)، افحص ملف PDF المحفوظ للتحقق من موضع الصورة، تنسيق النص، وتخطيط الجدول.
