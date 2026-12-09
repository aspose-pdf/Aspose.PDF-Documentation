---
title: إزالة الجداول من وثائق PDF الموجودة في C++
linktitle: إزالة الجداول
type: docs
weight: 50
url: /ar/cpp/removing-tables/
description: إزالة الجدول المكتشف أولاً أو جميع الجداول المكتشفة من صفحة PDF مختارة في C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: حذف جداول PDF المكتشفة باستخدام TableAbsorber في C++
Abstract: العثور على الجداول في صفحة PDF مختارة وإزالة واحدة أو جميع الجداول المكتشفة. كلا المثالين يعالجان الصفحة الأولى.
---

## إزالة الجدول الأول من صفحة

بعد اكتشاف الجداول على الصفحة 1، يزيل الكود الأول منها ويحفظ ملف PDF المعدل.

1. افتح ملف PDF المدخل كـ [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وحدد الصفحة 1.
2. استدعِ [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) للعثور على الجداول في تلك الصفحة.
3. استدعِ [`TableAbsorber::Remove()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/remove/) مع أول جدول مكتشف وحفظ ملف PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <system/collections/list.h>
#include <stdexcept>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveOneTable(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);
    if (absorber->get_TableList()->get_Count() == 0)
        throw std::runtime_error("No tables found");
    absorber->Remove(absorber->get_TableList()->idx_get(0));
    document->Save(outputFile);
}
```

## إزالة جميع الجداول المكتشفة من صفحة

لإزالة الجداول المكتشفة من الصفحة 1، يقوم الكود بإزالة كل واحدة منها ويقوم بحفظ ملف PDF المحدث.

1. افتح ملف PDF المدخل كـ [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وحدد الصفحة 1.
2. استدعِ [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) للعثور على الجداول في تلك الصفحة.
3. انسخ المكتشف [`AbsorbedTable`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedtable/) الكائنات إلى متجه قبل إزالتها.
4. استدعِ [`TableAbsorber::Remove()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/remove/) لكل جدول تم نسخه واحفظ ملف PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <system/collections/list.h>
#include <vector>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveAllTables(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);
    std::vector<SharedPtr<AbsorbedTable>> tables;
    for (auto table : absorber->get_TableList())
        tables.push_back(table);
    for (auto table : tables)
        absorber->Remove(table);
    document->Save(outputFile);
}
```

## مواضيع الجدول ذات الصلة

- [العمل مع الجداول](/pdf/ar/cpp/working-with-tables/)
- [إضافة جداول](/pdf/ar/cpp/adding-tables/)
- [استخراج الجداول](/pdf/ar/cpp/extracting-table/)
- [دمج الجداول مع مصادر البيانات](/pdf/ar/cpp/integrate-table/)
- [معالجة الجداول](/pdf/ar/cpp/manipulating-tables/)
