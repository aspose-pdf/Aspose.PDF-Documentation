---
title: استخراج الجداول من PDF باستخدام C++
linktitle: استخراج الجداول
type: docs
weight: 20
url: /ar/cpp/extracting-table/
description: قراءة صفوف الجداول والخلايا ومقاطع النص من ملف PDF موجود باستخدام C++.
lastmod: "2026-12-03"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: قراءة محتوى جدول PDF باستخدام TableAbsorber في C++
Abstract: فحص كل صفحة من PDF بحثًا عن الجداول باستخدام TableAbsorber. قراءة مقاطع النص في كل خلية مكتشفة وطباعة الصفوف إلى وحدة التحكم.
---

## استخراج الجداول من كل صفحة

فحص كل صفحة من ملف PDF موجود ينتج نص الجداول المكتشفة، والذي تقوم الشيفرة بطباعته إلى وحدة التحكم صفًا واحدًا في كل سطر.

1. افتح ملف PDF المدخل كـ [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وتكرّر صفحاته.
2. أنشئ جديدًا [`TableAbsorber`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/) لكل صفحة واستدع [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/).
3. استعرض [`AbsorbedTable`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedtable/) الصفوف و [`AbsorbedCell`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedcell/) الكائنات. اطبع مقاطع النص لكل خلية وانتهي كل صف بسطر جديد.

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
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/TextSegmentCollection.h>
#include <system/collections/list.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void Extract(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto page : document->get_Pages())
    {
        auto absorber = MakeObject<TableAbsorber>();
        absorber->Visit(page);
        for (auto table : absorber->get_TableList())
        {
            std::cout << "Table ----" << std::endl;
            for (auto row : table->get_RowList())
            {
                for (auto cell : row->get_CellList())
                {
                    std::cout << " | ";
                    for (auto fragment : cell->get_TextFragments())
                        for (auto segment : fragment->get_Segments())
                            std::cout << segment->get_Text();
                }
                std::cout << std::endl;
            }
        }
    }
}
```

## مواضيع الجدول ذات الصلة

- [العمل مع الجداول](/pdf/ar/cpp/working-with-tables/)
- [إضافة جداول](/pdf/ar/cpp/adding-tables/)
- [دمج الجداول مع مصادر البيانات](/pdf/ar/cpp/integrate-table/)
- [معالجة الجداول](/pdf/ar/cpp/manipulating-tables/)
- [إزالة الجداول](/pdf/ar/cpp/removing-tables/)
