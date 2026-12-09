---
title: فحص التحقق من حدود الشكل في PDF باستخدام C++
linktitle: تحقق من حدود الشكل
type: docs
weight: 70
url: /ar/cpp/checking-shape-bounds/
description: مراجعة المثال المعطل المقدم للتحقق مما إذا كان الشكل يتناسب داخل مخطط PDF الخاص به باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: مراجعة التحقق من حدود شكل المخطط في C++
Abstract: فحص كيف سيُمكّن المصدر المقدم التحقق من الحدود ويلتقط استثناءً عند إضافة مستطيل باستخدام Aspose.PDF for C++. تم التعليق على سير عمل التحقق من الحدود ولا يتم تنفيذه بواسطة الدالة كما هو مُقدَّم.
---

## التحقق من الحدود: مثال المصدر المعطل

إن إنشاء الصفحة وإعداد الرسم البياني والتحقق من الحدود داخل تعليق كتلي. الدالة النشطة لا تقوم بالتحقق من الحدود أو إضافة صفحة صراحةً.

1. أنشئ كائنًا من الفئة [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. افحص التكوين المعلق لقياس 100×100. [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/).
1. راجع الرسم [Aspose::Pdf::Drawing::Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/rectangle/) موجود عند x = -1.
1. افحص استدعاء UpdateBoundsCheckMode() مع ThrowExceptionIfDoesNotFit.
1. راجع إضافة الشكل ومعالج System::Exception.
1. احفظ PDF باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckMode.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Rectangle.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/exceptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void CheckShapeBounds(String outputFile)
{
    auto document = MakeObject<Document>();
    /*auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(100.0, 100.0);
    graph->set_Top(10);
    graph->set_Left(15);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::Box, 1, Color::get_Black()));
    page->get_Paragraphs()->Add(graph);

    auto rectangle = MakeObject<Aspose::Pdf::Drawing::Rectangle>(-1, 0, 50, 50);
    rectangle->get_GraphInfo()->set_FillColor(Color::get_Tomato());
    try
    {
        graph->get_Shapes()->UpdateBoundsCheckMode(BoundsCheckMode::ThrowExceptionIfDoesNotFit);
        graph->get_Shapes()->Add(rectangle);
    }
    catch (const System::Exception &ex)
    {
        std::cout << ex->get_Message() << std::endl;
    }*/

    document->Save(outputFile);
}
```
