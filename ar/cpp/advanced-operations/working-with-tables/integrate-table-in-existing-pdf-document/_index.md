---
title: إنشاء جداول PDF من CSV باستخدام C++
linktitle: دمج الجداول مع مصادر البيانات
type: docs
weight: 30
url: /ar/cpp/integrate-table/
description: قراءة أعمدة CSV المحددة وكتابة جدول إلى ملف PDF باستخدام C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: استيراد بيانات CSV إلى جدول PDF باستخدام C++
Abstract: قراءة السجلات المفصولة بفواصل وربط رؤوسها بأعمدة الجدول المحددة. كتابة الرأس وحتى 20 صفًا من البيانات إلى ملف PDF جديد.
---

## إنشاء جدول PDF من بيانات CSV

يُحوِّل استيراد CSV أربع حقول (المدينة، الدولة، عدد السكان، وISO3) إلى جدول PDF مع رأس مظلَّل وحتى 20 صفًا من البيانات.

1. اقرأ سطور CSV إلى صفوف وتحديد أسماء الرؤوس الأربعة المطلوبة.
2. أنشئ [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) مع حد خارجي وحد أسفل لكل خلية.
3. انسخ الرأس وما يصل إلى 20 صفًا من البيانات بترتيب الأعمدة المحدد. استخدم سلاسل فارغة للقيم المفقودة وظلل خلايا الرأس.
4. أضف الجدول إلى صفحة في جديد [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) واحفظ ملف PDF.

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
#include <system/io/file.h>
#include <system/array.h>
#include <vector>
#include <algorithm>
#include <stdexcept>
#include <initializer_list>

using namespace System;
using namespace Aspose::Pdf;

void CreatePdfFromCsv(String inputFile, String outputFile)
{
    std::vector<std::vector<String>> rows;
    for (const auto &line : System::IO::File::ReadAllLines(inputFile))
    {
        std::vector<String> row;
        String value;
        bool quoted = false;
        for (int i = 0; i < line.get_Length(); ++i)
        {
            auto ch = line[i];
            if (ch == u'"')
            {
                if (quoted && i + 1 < line.get_Length() && line[i + 1] == u'"')
                {
                    value += u'"';
                    ++i;
                }
                else
                    quoted = !quoted;
            }
            else if (ch == u',' && !quoted)
            {
                row.push_back(value);
                value = String::Empty;
            }
            else
                value += ch;
        }
        row.push_back(value);
        rows.push_back(row);
    }
    if (rows.empty())
        throw std::runtime_error("CSV file is empty");
    std::vector<size_t> columns;
    for (const auto &name : {u"city", u"country", u"population", u"iso3"})
    {
        auto it = std::find(rows[0].begin(), rows[0].end(), String(name));
        if (it == rows[0].end())
            throw std::runtime_error("Required CSV column is missing");
        columns.push_back(it - rows[0].begin());
    }
    auto document = MakeObject<Document>();
    auto table = MakeObject<Table>();
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1.0f, Color::get_LightGray()));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::Bottom, 1.0f, Color::get_LightGray()));
    for (size_t i = 0; i < std::min<size_t>(21, rows.size()); ++i)
    {
        auto row = table->get_Rows()->Add();
        if (i == 0)
            row->set_IsRowBroken(false);
        for (auto column : columns)
        {
            auto cell = row->get_Cells()->Add(column < rows[i].size() ? rows[i][column] : String::Empty);
            if (i == 0)
                cell->set_BackgroundColor(Color::get_LightGray());
        }
    }
    document->get_Pages()->Add()->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

## مواضيع الجدول ذات الصلة

- [العمل مع الجداول](/pdf/ar/cpp/working-with-tables/)
- [إضافة جداول](/pdf/ar/cpp/adding-tables/)
- [استخراج الجداول](/pdf/ar/cpp/extracting-table/)
- [معالجة الجداول](/pdf/ar/cpp/manipulating-tables/)
- [إزالة الجداول](/pdf/ar/cpp/removing-tables/)
