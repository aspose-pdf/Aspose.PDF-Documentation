---
title: إضافة جداول إلى PDF باستخدام C++
linktitle: إضافة جداول
type: docs
weight: 10
url: /ar/cpp/adding-tables/
description: إنشاء جداول PDF مع امتدادات الخلايا، والصور، والحدود، والمسافات الداخلية، وتكرار رؤوس الجداول في C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: إنشاء وتنسيق جداول PDF في C++
Abstract: أنشئ جداولًا بخلايا منسقة، وصور، وقطع LaTeX. تحكم في حجم الأعمدة، وفواصل الصفحات، والصفوف أو الأعمدة المتكررة.
---

## إنشاء جداول أساسية

### إنشاء جدول

ملف PDF المُولَّد يحتوي على جدول من ثلاث أعمدة يتضمن عشرة صفوف من نص عينة.

1. أنشئ [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/), أضف صفحة، وأنشئ [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/).
2. استخدم [`BorderInfo`](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/) لضبط حدود رمادية فاتحة للجدول وخلاياه.
3. أضف 10 صفوف مع ثلاث خلايا نصية لكل منها عبر [`Rows`](https://reference.aspose.com/pdf/cpp/aspose.pdf/rows/) و [`Cells`](https://reference.aspose.com/pdf/cpp/aspose.pdf/cells/).
4. أضف الجدول إلى الصفحة [`Paragraphs`](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) جمع وحفظ ملف PDF.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>

using namespace System;
using namespace Aspose::Pdf;

void CreateTable(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 5, Color::get_LightGray()));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 5, Color::get_LightGray()));
    for (int rowCount = 0; rowCount < 10; rowCount++)
    {
        auto row = table->get_Rows()->Add();
        row->get_Cells()->Add(String(u"Column (") + String::Format(u"{0}", rowCount) + String(u", 1)"));
        row->get_Cells()->Add(String(u"Column (") + String::Format(u"{0}", rowCount) + String(u", 2)"));
        row->get_Cells()->Add(String(u"Column (") + String::Format(u"{0}", rowCount) + String(u", 3)"));
    }
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

### إضافة صورة إلى خلية جدول

جدول من عمودين يعرض مسار ملف المصدر إلى جانب معاينة صورة بحجم 50×50 نقطة.

1. أنشئ عمودين [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) وأضف صفًا.
2. ضع مسار صورة الإدخال في الخلية الأولى كـ [`TextFragment`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).
3. حمّل الملف إلى [`Image`](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/), اضبط عرضه وارتفاعه إلى 50 نقطة، وأضفه إلى فقرات الخلية الثانية.
4. أضف الجدول إلى الصفحة [`Paragraphs`](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) جمع وحفظ ملف PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddImage(String inputFile, String outputFile)
{

    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    table->set_ColumnWidths(u"200 100");

    auto row = table->get_Rows()->Add();
    row->get_Cells()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(inputFile));
    auto image = MakeObject<Image>();
    image->set_File(inputFile);
    image->set_FixWidth(50);
    image->set_FixHeight(50);
    row->get_Cells()->Add()->get_Paragraphs()->Add(image);

    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);

}
```

### إضافة صور SVG إلى جدول

قم بإنشاء كتالوج SVG في ملف PDF عن طريق إعطاء كل ملف صفه الخاص مع المسار ومعاينة.

1. مرّر الدليل الذي يحتوي على ملفات SVG الثلاثة المُسماة كمسار الإدخال.
2. أنشئ عمودين [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) وأضف صفًا لكل ملف.
3. أضف مسار الملف إلى الخلية الأولى و [`Image`](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) مع الـ `Svg` نوع الملف والأبعاد الثابتة إلى الخلية الثانية.
4. أضف الجدول إلى الصفحة [`Paragraphs`](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) جمع وحفظ ملف PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/ImageFileType.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <system/io/path.h>
#include <vector>
#include <initializer_list>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddSvgImage(String inputFile, String outputFile)
{
    std::vector<String> imageFiles;
    for (const auto &name : {u"genetic-algorithm-svgrepo-com.svg", u"genetic-research-svgrepo-com.svg",
                             u"gene-structure-svgrepo-com.svg"})
        imageFiles.push_back(System::IO::Path::Combine(inputFile, name));

    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    table->set_ColumnWidths(u"200 100");
    for (const auto &imageFile : imageFiles)
    {
        auto row = table->get_Rows()->Add();
        row->get_Cells()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(imageFile));
        auto image = MakeObject<Image>();
        image->set_FileType(ImageFileType::Svg);
        image->set_File(imageFile);
        image->set_FixWidth(50);
        image->set_FixHeight(50);
        row->get_Cells()->Add()->get_Paragraphs()->Add(image);
    }
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

### مد الصفوف والأعمدة

خلية واحدة تمتد عبر عمودين، والأخرى تمتد عبر صفين، لتظهر الطريقتين لدمج الخلايا.

1. أنشئ [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) مع خمسة صفوف وتخطيط بأربع أعمدة.
2. استخدم [`Cell::set_ColSpan()`](https://reference.aspose.com/pdf/cpp/aspose.pdf/cell/set_colspan/) لتمتد عبر عمودين في الصف الثاني.
3. استخدم [`Cell::set_RowSpan()`](https://reference.aspose.com/pdf/cpp/aspose.pdf/cell/set_rowspan/) لتغطية الصف الرابع والخامس وتخطي العمود المشغول عند ملء الصف الخامس.
4. أضف الجدول إلى الصفحة [`Paragraphs`](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) جمع وحفظ ملف PDF.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>

using namespace System;
using namespace Aspose::Pdf;

void AddRowspanOrColspan(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 0.5f, Color::get_Black()));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 0.5f, Color::get_Black()));

    auto row1 = table->get_Rows()->Add();
    for (int cellCount = 1; cellCount < 5; cellCount++)
    {
        row1->get_Cells()->Add(String(u"Test 1") + String::Format(u"{0}", cellCount));
    }

    auto row2 = table->get_Rows()->Add();
    row2->get_Cells()->Add(u"Test 2 1");
    auto cell = row2->get_Cells()->Add(u"Test 2 2");
    cell->set_ColSpan(2);
    row2->get_Cells()->Add(u"Test 2 4");

    auto row3 = table->get_Rows()->Add();
    row3->get_Cells()->Add(u"Test 3 1");
    row3->get_Cells()->Add(u"Test 3 2");
    row3->get_Cells()->Add(u"Test 3 3");
    row3->get_Cells()->Add(u"Test 3 4");

    auto row4 = table->get_Rows()->Add();
    row4->get_Cells()->Add(u"Test 4 1");
    cell = row4->get_Cells()->Add(u"Test 4 2");
    cell->set_RowSpan(2);
    row4->get_Cells()->Add(u"Test 4 3");
    row4->get_Cells()->Add(u"Test 4 4");

    auto row5 = table->get_Rows()->Add();
    row5->get_Cells()->Add(u"Test 5 1");
    row5->get_Cells()->Add(u"Test 5 3");
    row5->get_Cells()->Add(u"Test 5 4");

    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

### تطبيق حدود على الجداول والخلايا

حد خارجي أكثر سمكًا يحيط بشبكة الخلايا، وتعرض خلية واحدة نصها مع تعطيل الالتفاف.

1. أنشئ عمود ثلاثي [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) وأضفه إلى الصفحة.
2. استخدم [`BorderInfo`](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/) لتعيين حد خارجي بسُمك نقطة واحدة وحدف خلية افتراضي بسُمك 0.1 نقطة.
3. عيّن حشو الخلية الافتراضي باستخدام [`MarginInfo`](https://reference.aspose.com/pdf/cpp/aspose.pdf/margininfo/), ملء صفين، وتعطيل التفاف النص في الخلية الثالثة من الصف الأول [`Cell`](https://reference.aspose.com/pdf/cpp/aspose.pdf/cell/).
4. احفظ [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) إلى ملف PDF الناتج.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddBorders(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    page->get_Paragraphs()->Add(table);
    table->set_ColumnWidths(u"50 50 50");
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 0.1f));
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1));
    table->set_DefaultCellPadding(MakeObject<MarginInfo>(5, 5, 5, 5));

    auto row1 = table->get_Rows()->Add();
    row1->get_Cells()->Add(u"col1");
    row1->get_Cells()->Add(u"col2");
    row1->get_Cells()->Add();
    row1->get_Cells()->idx_get(2)->get_Paragraphs()->Add(
        MakeObject<TextFragment>(u"col3 with large text string"));
    row1->get_Cells()->idx_get(2)->set_IsWordWrapped(false);

    auto row2 = table->get_Rows()->Add();
    row2->get_Cells()->Add(u"item1");
    row2->get_Cells()->Add(u"item2");
    row2->get_Cells()->Add(u"item3");
    document->Save(outputFile);
}
```

## تخطيط الجدول وتحديد الحجم

### ضبط هوامش الجدول وتعبئة الخلايا

تتحكم هوامش الجدول في المسافة حول الجدول، بينما يحدد حشو الخلية المسافة بين حدود الخلية ومحتوياتها.

1. أنشئ عمود ثلاثي [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) مع حدود خارجية وحدود الخلايا.
2. استخدم [`MarginInfo`](https://reference.aspose.com/pdf/cpp/aspose.pdf/margininfo/) لتعيين هامش الجدول الخارجي وحشو الخلية الافتراضي بشكل مستقل.
3. املأ صفين، عطل الالتفاف في الخلية الثالثة للصف الأول، واحفظ ملف PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddMarginsOrPadding(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    page->get_Paragraphs()->Add(table);
    table->set_ColumnWidths(u"50 50 50");
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 0.1f));
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1));
    table->set_DefaultCellPadding(MakeObject<MarginInfo>(5, 10, 5, 15));
    table->set_Margin(MakeObject<MarginInfo>(3, 3, 3, 3));

    auto row1 = table->get_Rows()->Add();
    row1->get_Cells()->Add(u"col1");
    row1->get_Cells()->Add(u"col2");
    row1->get_Cells()->Add();
    row1->get_Cells()->idx_get(2)->get_Paragraphs()->Add(
        MakeObject<TextFragment>(u"col3 with large text string"));
    row1->get_Cells()->idx_get(2)->set_IsWordWrapped(false);

    auto row2 = table->get_Rows()->Add();
    row2->get_Cells()->Add(u"item1");
    row2->get_Cells()->Add(u"item2");
    row2->get_Cells()->Add(u"item3");
    document->Save(outputFile);
}
```

### ملاءمة الأعمدة للعرض المتاح

يضبط حجم الأعمدة التلقائي جدول الأعمدة الثلاثة ليتناسب مع عرض الصفحة المتاح.

1. أضف ثلاثة أعمدة [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) إلى صفحة وتحديد عرض الأعمدة الأولية.
2. اضبط [`ColumnAdjustment`](https://reference.aspose.com/pdf/cpp/aspose.pdf/columnadjustment/) الوضع إلى `AutoFitToWindow`.
3. اضبط الحدود والمسافات الداخلية، واملأ صفين، واحفظ ملف PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/ColumnAdjustment.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>

using namespace System;
using namespace Aspose::Pdf;

void AutoFit(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    page->get_Paragraphs()->Add(table);
    table->set_ColumnWidths(u"50 50 50");
    table->set_ColumnAdjustment(ColumnAdjustment::AutoFitToWindow);
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 0.1f));
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1));
    table->set_DefaultCellPadding(MakeObject<MarginInfo>(5, 5, 5, 5));

    auto row1 = table->get_Rows()->Add();
    row1->get_Cells()->Add(u"col1");
    row1->get_Cells()->Add(u"col2");
    row1->get_Cells()->Add(u"col3");
    auto row2 = table->get_Rows()->Add();
    row2->get_Cells()->Add(u"item1");
    row2->get_Cells()->Add(u"item2");
    row2->get_Cells()->Add(u"item3");
    document->Save(outputFile);
}
```

### دمج العناوين المدمجة مع الأعمدة المتكررة

الخلايا العنوانية الملونة تمتد عبر عدة أعمدة في جدول عريض حيث يتم تكرار العمودين الأولين عند الانقسام.

1. أضف [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) إلى الصفحة، قم بتكوين الانقسام العمودي، واضبط العمودين الأولين للتكرار.
2. عيّن الافتراضي [`BorderInfo`](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/) للخلايا وبناء عنوان يحتوي على خلايا ملونة تمتد عبر عمودين أو ثلاثة أعمدة.
3. أضف ثلاث صفوف تحتوي كل منها على 17 خلية واحفظ ملف PDF.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Table/VerticalBroken.h>

using namespace System;
using namespace Aspose::Pdf;

void AddTableHideBorders(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    table->set_Broken(TableBroken::Vertical);
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All));
    table->set_RepeatingColumnsCount(2);
    page->get_Paragraphs()->Add(table);

    auto row = table->get_Rows()->Add();
    auto cell = row->get_Cells()->Add(u"header 1");
    cell->set_ColSpan(2);
    cell->set_BackgroundColor(Color::get_LightGray());
    row->get_Cells()->Add(u"header 3");
    auto cell2 = row->get_Cells()->Add(u"header 4");
    cell2->set_ColSpan(2);
    cell2->set_BackgroundColor(Color::get_LightBlue());
    row->get_Cells()->Add(u"header 6");
    auto cell3 = row->get_Cells()->Add(u"header 7");
    cell3->set_ColSpan(2);
    cell3->set_BackgroundColor(Color::get_LightGreen());
    auto cell4 = row->get_Cells()->Add(u"header 9");
    cell4->set_ColSpan(3);
    cell4->set_BackgroundColor(Color::get_LightCoral());
    for (int i = 12; i < 18; i++)
    {
        row->get_Cells()->Add(String(u"header ") + String::Format(u"{0}", i));
    }

    for (int rowCounter = 0; rowCounter < 3; rowCounter++)
    {
        auto row1 = table->get_Rows()->Add();
        for (int i = 1; i < 18; i++)
        {
            row1->get_Cells()->Add(String(u"col ") + String::Format(u"{0}", rowCounter) + String(u", ") +
                                   String::Format(u"{0}", i));
        }
    }
    document->Save(outputFile);
}
```

### تدوير زوايا الجدول

يقوم نصف قطر بقيمة 15 نقطة بتدوير الزوايا الخارجية لجدول PDF.

1. أنشئ [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) و قم بتكوين [`BorderInfo`](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/) بنصف قطر زاوية قدره 15 نقطة.
2. اضبط نمط زاوية الجدول إلى `Round` وتعيين الحد.
3. أضف 10 صفوف تتكون كل منها من ثلاث خلايا، واربط الجدول بالصفحة، ثم احفظ ملف PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderCornerStyle.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>

using namespace System;
using namespace Aspose::Pdf;

void CreateTableWithRoundCorner(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    auto borderInfo = MakeObject<BorderInfo>(BorderSide::All);
    borderInfo->set_RoundedBorderRadius(15);
    table->set_CornerStyle(BorderCornerStyle::Round);
    table->set_Border(borderInfo);
    for (int rowCount = 0; rowCount < 10; rowCount++)
    {
        auto row = table->get_Rows()->Add();
        row->get_Cells()->Add(String(u"Column (") + String::Format(u"{0}", rowCount) + String(u", 1)"));
        row->get_Cells()->Add(String(u"Column (") + String::Format(u"{0}", rowCount) + String(u", 2)"));
        row->get_Cells()->Add(String(u"Column (") + String::Format(u"{0}", rowCount) + String(u", 3)"));
    }
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

## إضافة محتوى منسق إلى الخلايا

### إضافة مقاطع LaTeX إلى الخلايا

تظهر مقاطع LaTeX داخل خلايا جدول PDF الذي تم إنشاؤه.

1. أنشئ [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) مع حدود خارجية وخلايا باللون الرمادي الفاتح.
2. أضف تسعة صفوف وأدخل [`TeXFragment`](https://reference.aspose.com/pdf/cpp/aspose.pdf/texfragment/) في كل من الخلايا الثلاث لعرض النص المنسق.
3. أضف الجدول إلى الصفحة [`Paragraphs`](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) جمع وحفظ ملف PDF.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/TeXFragment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>

using namespace System;
using namespace Aspose::Pdf;

void AddLatexFragments(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();
	auto table = MakeObject<Table>();
	table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 0.5f, Color::get_LightGray()));
	table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 0.5f, Color::get_LightGray()));
	for (int rowCount = 1; rowCount < 10; rowCount++)
	{
		auto row = table->get_Rows()->Add();
		row->get_Cells()->Add()->get_Paragraphs()->Add(MakeObject<TeXFragment>(
			String(u"Column $\\mathbf{(") + String::Format(u"{0}", rowCount) + String(u", 1)}$")));
		row->get_Cells()->Add()->get_Paragraphs()->Add(
			MakeObject<TeXFragment>(String(u"Column \\tiny{(") +String::Format(u"{0}", rowCount) + String(u", 2)}$")));
		row->get_Cells()->Add()->get_Paragraphs()->Add(MakeObject<TeXFragment>(
			String(u"Column $\\underline{(") + String::Format(u"{0}", rowCount) + String(u", 3)}$")));
	}
	page->get_Paragraphs()->Add(table);
	document->Save(outputFile);
}
```

## التحكم في ترقيم صفحات الجدول

### بدء صفوف الجدول المحددة في صفحة جديدة

تبدأ الصفوف المختارة في جدول ذو عمودين في صفحة جديدة.

1. أنشئ عمودين [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) مع حدود حمراء.
2. املأ 201 صفًا واستدعِ [`Row::set_IsInNewPage()`](https://reference.aspose.com/pdf/cpp/aspose.pdf/row/set_isinnewpage/) في مؤشرات الصف 10، 20، وهكذا حتى 200.
3. أضف الجدول إلى الصفحة [`Paragraphs`](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) جمع وحفظ ملف PDF.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void InsertPageBreak(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Red()));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, Color::get_Red()));
    table->set_ColumnWidths(u"100 100");
    for (int counter = 0; counter < 201; counter++)
    {
        auto row = MakeObject<Row>();
        table->get_Rows()->Add(row);
        row->get_Cells()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(
            String(u"Cell ") + String::Format(u"{0}", counter) + String(u", 0")));
        row->get_Cells()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(
            String(u"Cell ") + String::Format(u"{0}", counter) + String(u", 1")));
        if (counter % 10 == 0 && counter != 0)
        {
            row->set_IsInNewPage(true);
        }
    }
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

### بدء جدولًا ثانياً في صفحة جديدة

في ملف PDF المناظر الطبيعية، يبدأ الجدول الثاني على صفحة جديدة.

1. اضبط [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) الصفحة افتراضيًا أفقية مع هوامش 37 نقطة وتضيف صفحة.
2. أضف عمودين [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) مع 120 صفًا ثابت الارتفاع، ثم أنشئ جدولًا ثانيًا بـ 10 صفوف.
3. استدعِ [`BaseParagraph::set_IsInNewPage()`](https://reference.aspose.com/pdf/cpp/aspose.pdf/baseparagraph/set_isinnewpage/) في الجدول الثاني، أضفه إلى مجموعة الفقرات نفسها، واحفظ ملف PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTableOnNewPage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_PageInfo()->get_Margin()->set_Left(37);
    document->get_PageInfo()->get_Margin()->set_Right(37);
    document->get_PageInfo()->get_Margin()->set_Top(37);
    document->get_PageInfo()->get_Margin()->set_Bottom(37);
    document->get_PageInfo()->set_IsLandscape(true);

    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    table->set_ColumnWidths(u"50 100");
    for (int i = 1; i < 121; i++)
    {
        auto row = table->get_Rows()->Add();
        row->set_FixedRowHeight(15);
        row->get_Cells()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Content 1"));
        row->get_Cells()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Content 2"));
    }
    page->get_Paragraphs()->Add(table);

    auto table1 = MakeObject<Table>();
    table1->set_ColumnWidths(u"100 100");
    for (int i = 1; i < 11; i++)
    {
        auto row = table1->get_Rows()->Add();
        row->get_Cells()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Content 3"));
        row->get_Cells()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Content 4"));
    }
    table1->set_IsInNewPage(true);
    page->get_Paragraphs()->Add(table1);
    document->Save(outputFile);
}
```

### تكرار صفوف العنوان عبر الصفحات

الصفّان الأولان يعملان كعناوين رأسية ويتكرران في كل صفحة متابعة.

1. اضبط [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) وضعية الإيقاف إلى `Vertical` وقم بتكوين الصفين الأولين لتكرارهما.
2. استخدم [`TextState`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) لتنسيق الصفوف المتكررة بخط Times New Roman أحمر بحجم 12 نقطة. تأكد من أن الخط متاح في بيئة التشغيل.
3. أضف صفين عنوانيين بألوان خلفية مختلفة، ثم أضف 100 صف بيانات.
4. أضف الجدول إلى الصفحة [`Paragraphs`](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) جمع وحفظ ملف PDF.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Table/VerticalBroken.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddRepeatingRows(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    table->set_Broken(TableBroken::Vertical);
    table->set_RepeatingRowsCount(2);
    auto textState = MakeObject<TextState>();
    textState->set_FontSize(12);
    textState->set_Font(FontRepository::FindFont(u"Times New Roman"));
    textState->set_ForegroundColor(Color::get_Red());
    table->set_RepeatingRowsStyle(textState);
    table->set_ColumnWidths(u"100 100 100");
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 0.5f, Color::get_Black()));
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1, Color::get_Black()));

    auto headerRow1 = table->get_Rows()->Add();
    headerRow1->get_Cells()->Add(u"Header 1-1");
    headerRow1->get_Cells()->Add(u"Header 1-2");
    headerRow1->get_Cells()->Add(u"Header 1-3");
    for (auto cell : headerRow1->get_Cells())
    {
        cell->set_BackgroundColor(Color::get_LightGray());
    }
    auto headerRow2 = table->get_Rows()->Add();
    headerRow2->get_Cells()->Add(u"Header 2-1");
    headerRow2->get_Cells()->Add(u"Header 2-2");
    headerRow2->get_Cells()->Add(u"Header 2-3");
    for (auto cell : headerRow2->get_Cells())
    {
        cell->set_BackgroundColor(Color::get_LightBlue());
    }
    for (int i = 1; i < 101; i++)
    {
        auto row = table->get_Rows()->Add();
        row->get_Cells()->Add(String(u"Data ") + String::Format(u"{0}", i) + String(u"-1"));
        row->get_Cells()->Add(String(u"Data ") + String::Format(u"{0}", i) + String(u"-2"));
        row->get_Cells()->Add(String(u"Data ") + String::Format(u"{0}", i) + String(u"-3"));
    }
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

### تكرار الأعمدة عندما ينقسم الجدول أفقياً

عند تقسيم الجدول الواسع إلى أقسام على صفحة A5 أفقية، تتكرر الأعمدة المُكوَّنة.

1. أضف صفحة A5 أفقية وأنشئ [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) مع الـ `VerticalInSamePage` وضع الإيقاف.
2. استخدم `AutoFitToContent` واضبط الأعمدة الخمسة الأولى لتكرارها.
3. املأ 17 عمودًا عبر صف الرأس وخمسة صفوف بيانات، وظلل الأعمدة المتكررة، واحفظ ملف PDF.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/ColumnAdjustment.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/PageSize.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Table/VerticalBroken.h>

using namespace System;
using namespace Aspose::Pdf;

void AddRepeatingColumns(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->SetPageSize(PageSize::get_A5()->get_Height(), PageSize::get_A5()->get_Width());
    auto border = MakeObject<BorderInfo>(BorderSide::All, 0.5f, Color::get_LightGray());
    auto table = MakeObject<Table>();
    table->set_Broken(TableBroken::VerticalInSamePage);
    table->set_ColumnAdjustment(ColumnAdjustment::AutoFitToContent);
    table->set_RepeatingColumnsCount(5);
    table->set_Border(border);
    table->set_DefaultCellBorder(border);
    page->get_Paragraphs()->Add(table);

    auto row = table->get_Rows()->Add();
    for (int i = 1; i < 6; i++)
    {
        auto cell = row->get_Cells()->Add(String(u"header ") + String::Format(u"{0}", i));
        cell->set_BackgroundColor(Color::get_LightGray());
    }
    for (int i = 6; i < 18; i++)
    {
        row->get_Cells()->Add(String(u"header ") + String::Format(u"{0}", i));
    }

    for (int rowCounter = 1; rowCounter < 6; rowCounter++)
    {
        row = table->get_Rows()->Add();
        for (int i = 1; i < 6; i++)
        {
            auto cell = row->get_Cells()->Add(String(u"cell ") + String::Format(u"{0}", rowCounter) +
                                              String(u",") + String::Format(u"{0}", i));
            cell->set_BackgroundColor(Color::get_LightGray());
        }
        for (int i = 6; i < 18; i++)
        {
            row->get_Cells()->Add(String(u"cell ") + String::Format(u"{0}", rowCounter) + String(u",") +
                                  String::Format(u"{0}", i));
        }
    }
    document->Save(outputFile);
}
```

### تدوير النص داخل خلايا الجدول

أربعة خلايا متجاورة تعرض نصًا مُتمركزًا بزاوية 0، 90، 180، و270 درجة.

1. أنشئ مع حدود [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) وأضف واحد [`Row`](https://reference.aspose.com/pdf/cpp/aspose.pdf/row/) بحد أدنى للارتفاع قدره 200 نقطة.
2. أضف أربع خلايا وضعها في الوسط a [`TextFragment`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) في كل واحدة.
3. اضبط [`TextFragmentState`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/) الدوران إلى 0، 90، 180، و 270 درجة على التوالي.
4. أضف الجدول إلى الصفحة [`Paragraphs`](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) جمع وحفظ ملف PDF.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RotatedTextTable(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto table = MakeObject<Table>();
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 0.5f, Color::get_Black()));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 0.5f, Color::get_Black()));
    auto row = table->get_Rows()->Add();
    row->set_MinRowHeight(200);
    for (int cellCount = 0; cellCount < 4; cellCount++)
    {
        auto cell = row->get_Cells()->Add();
        auto textFragment =
            MakeObject<TextFragment>(String(u"Cell 1 ") + String::Format(u"{0}", (cellCount - 1)));
        textFragment->get_TextState()->set_Rotation(90 * cellCount);
        textFragment->set_HorizontalAlignment(HorizontalAlignment::Center);
        cell->get_Paragraphs()->Add(textFragment);
    }
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

## مواضيع الجدول ذات الصلة

- [العمل مع الجداول](/pdf/ar/cpp/working-with-tables/)
- [استخراج الجداول](/pdf/ar/cpp/extracting-table/)
- [دمج الجداول مع مصادر البيانات](/pdf/ar/cpp/integrate-table/)
- [معالجة الجداول](/pdf/ar/cpp/manipulating-tables/)
- [إزالة الجداول](/pdf/ar/cpp/removing-tables/)
