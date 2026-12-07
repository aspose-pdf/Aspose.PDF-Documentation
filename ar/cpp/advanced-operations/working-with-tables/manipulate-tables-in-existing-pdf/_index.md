---
title: تحديث الجداول في مستندات PDF الحالية في C\u002B\u002B
linktitle: معالجة الجداول
type: docs
weight: 40
url: /ar/cpp/manipulating-tables/
description: تغيير نص الخلية أو استبدال جدول مكتشف في الصفحة الأولى من ملف PDF في C\u002B\u002B.
lastmod: "2026-12-07"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: تحرير نص جدول PDF واستبدال الجداول في C\u002B\u002B
Abstract: استخدام TableAbsorber لتحديد الجداول في صفحة PDF. تحديث جزء الخلية أو استبدال الجدول المكتشف بجدول تم إنشاؤه حديثًا.
---

## استبدال النص في خلية جدول

لتحديث خلية واحدة، يغير الكود الجزء النصي الثاني في الخلية العلوية اليسرى للجدول الأول المكتشف في الصفحة 1 ويحفظ ملف PDF.

1. افتح ملف PDF المدخل كـ [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وحدد الصفحة 1.
2. استدعِ [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) للعثور على الجداول في تلك الصفحة.
3. حدد الجدول الأول، صفه الأول، و أوله [`AbsorbedCell`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedcell/).
4. عيّن نص الثاني [`TextFragment`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) إلى `New Value`. العينة تتطلب على الأقل جزئين نصيين في تلك الخلية.
5. احفظ [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) إلى ملف PDF الناتج.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedCell.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedRow.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <system/collections/list.h>
#include <stdexcept>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceCells(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);
    if (absorber->get_TableList()->get_Count() == 0)
        throw std::runtime_error("No tables found");
    auto rows = absorber->get_TableList()->idx_get(0)->get_RowList();
    if (rows->get_Count() == 0)
        throw std::runtime_error("The target table has no rows");
    auto cells = rows->idx_get(0)->get_CellList();
    if (cells->get_Count() == 0)
        throw std::runtime_error("The target row has no cells");
    auto fragments = cells->idx_get(0)->get_TextFragments();
    if (fragments->get_Count() == 0)
        throw std::runtime_error("The target cell has no text fragments");
    fragments->idx_get(1)->set_Text(u"New Value");
    document->Save(outputFile);
}
```

## استبدال جدول موجود

يحل جدول جديد مكوّن من صفّين وثلاثة أعمدة محل أول جدول تم اكتشافه في الصفحة 1.

1. افتح ملف PDF المدخل كـ [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وحدد الصفحة 1.
2. استدعِ [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) للعثور على الجداول في تلك الصفحة.
3. أنشئ جديد [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) مع صفّين، ثلاثة أعمدة، وحدود خلايا افتراضية.
4. استدعِ [`TableAbsorber::Replace()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/replace/) لإستبدال أول جدول تم اكتشافه، ثم حفظ ملف PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <system/collections/list.h>
#include <stdexcept>
#include <initializer_list>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTable(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);
    if (absorber->get_TableList()->get_Count() == 0)
        throw std::runtime_error("No tables found");
    auto table = MakeObject<Table>();
    table->set_ColumnWidths(u"100 100 100");
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 1.0f));
    auto row = table->get_Rows()->Add();
    for (const auto &text : {u"Col 1", u"Col 2", u"Col 3"})
        row->get_Cells()->Add(text);
    row = table->get_Rows()->Add();
    for (const auto &text : {u"Col 12", u"Col 22", u"Col 32"})
        row->get_Cells()->Add(text);
    absorber->Replace(page, absorber->get_TableList()->idx_get(0), table);
    document->Save(outputFile);
}
```

## مواضيع الجدول ذات الصلة

- [العمل مع الجداول](/pdf/ar/cpp/working-with-tables/)
- [إضافة جداول](/pdf/ar/cpp/adding-tables/)
- [استخراج الجداول](/pdf/ar/cpp/extracting-table/)
- [دمج الجداول مع مصادر البيانات](/pdf/ar/cpp/integrate-table/)
- [إزالة الجداول](/pdf/ar/cpp/removing-tables/)
