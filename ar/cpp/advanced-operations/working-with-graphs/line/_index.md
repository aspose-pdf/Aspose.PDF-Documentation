---
title: رسم خطوط PDF في C++
linktitle: إضافة خط
type: docs
weight: 40
url: /ar/cpp/add-line/
description: رسم خط متقطع وقطريات تمتد عبر الصفحة، وفحص مثال لخط مُعطَّل باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تنسيق خطوط PDF ورسم قطريات عبر الصفحة في C++
Abstract: تعلم كيفية تكوين نمط الشرط الخطية ورسم القطرات عبر صفحة PDF باستخدام Aspose.PDF for C++. يتضمن المثال الأساسي المقدم أيضًا مع ترك عبارات الرسم مُعَلَّقة.
---

## خط أساسي: مثال المصدر معطل

إنشاء الصفحة وجميع عبارات الرسم مُعَلَّقة. الكود النشط يُنشئ مستندًا فقط ويستدعي Save(); ولا يرسم خطًا ولا يضيف صفحة صراحةً.

1. أنشئ كائنًا من الفئة [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. فحص الصفحة المُعَلَّقة، [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/), و [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/) تصريحات الإنشاء.
1. راجع إعدادات الشرط المعلقة والإضافة إلى الأشكال.
1. احفظ PDF باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Line.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void AddLine(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 400.0);
    page->get_Paragraphs()->Add(graph);

    auto line = MakeObject<Line>(MakeArray<float>({100, 100, 200, 100}));
    line->get_GraphInfo()->set_DashArray(MakeArray<int>({0, 1, 0}));
    line->get_GraphInfo()->set_DashPhase(1);
    graph->get_Shapes()->Add(line);

    document->Save(outputFile);
}
```

## ارسم خطًا بنمط متقطع

إحداثيات الخط المصدر تتجاوز عرض الرسم البياني المعلن. راجع أبعاد الرسم وسلوك الحدود عند تعديل هذا المثال.

1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وأضف صفحة.
1. أنشئ 100×400 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) وأضفه إلى فقرات الصفحة.
1. أنشئ [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/) من (100, 100) إلى (200, 100).
1. عيّن لون الحد إلى الأحمر.
1. اضبط DashArray إلى {0, 1, 0} و DashPhase إلى 1 عبر [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/).
1. أضف السطر إلى Shapes.
1. احفظ PDF باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Line.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void AddDottedDashedLine(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(100.0, 400.0);
    page->get_Paragraphs()->Add(graph);

    auto line = MakeObject<Line>(MakeArray<float>({100, 100, 200, 100}));
    line->get_GraphInfo()->set_Color(Color::get_Red());
    line->get_GraphInfo()->set_DashArray(MakeArray<int>({0, 1, 0}));
    line->get_GraphInfo()->set_DashPhase(1);
    graph->get_Shapes()->Add(line);

    document->Save(outputFile);
}
```

## ارسم قطريين عبر الصفحة

1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وأضف صفحة.
1. عيّن جميع هوامش الصفحة إلى الصفر.
1. أنشئ [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) مع عرض وارتفاع الصفحة.
1. اقرأ إحداثيات زوايا مستطيل الصفحة.
1. أنشئ اثنين [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/) كائنات تربط الزوايا المتقابلة.
1. أضف الخطين إلى الأشكال.
1. أضف الـ [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) إلى فقرات الصفحة.
1. احفظ PDF باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Line.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void DrawLineAcrossPage(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->get_PageInfo()->get_Margin()->set_Left(0);
    page->get_PageInfo()->get_Margin()->set_Right(0);
    page->get_PageInfo()->get_Margin()->set_Bottom(0);
    page->get_PageInfo()->get_Margin()->set_Top(0);

    auto graph = MakeObject<Graph>(page->get_PageInfo()->get_Width(), page->get_PageInfo()->get_Height());
    const float x1 = static_cast<float>(page->get_Rect()->get_LLX());
    const float x2 = static_cast<float>(page->get_Rect()->get_URX());
    const float y1 = static_cast<float>(page->get_Rect()->get_URY());
    const float y2 = static_cast<float>(page->get_Rect()->get_LLY());
    auto line = MakeObject<Line>(MakeArray<float>({x1, y1, x2, y2}));
    graph->get_Shapes()->Add(line);

    auto line2 = MakeObject<Line>(MakeArray<float>({x1, y2, x2, y1}));
    graph->get_Shapes()->Add(line2);
    page->get_Paragraphs()->Add(graph);

    document->Save(outputFile);
}
```
