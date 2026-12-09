---
title: رسم أشكال القوس في PDF باستخدام C++
linktitle: إضافة قوس
type: docs
weight: 10
url: /ar/cpp/add-arc/
description: ارسم أقواس ملونة وقم بإنشاء مثال قوس مملوء داخل رسومات PDF باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: إنشاء رسومات أقواس ملونة ومملوءة في PDF باستخدام C++
Abstract: تعلم كيفية إضافة أشكال القوس إلى رسم بياني باستخدام Aspose.PDF for C++. تقوم الأمثلة بتكوين ألوان الحد وتجمع قوسًا مع قطع خط لإنشاء رسم مملوء.
---

## رسم أقواس ملونة

1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وأضف صفحة.
1. أنشئ 400-بـ-400 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) وامنحها لونًا أخضر [BorderInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/).
1. أنشئ ثلاثة [Arc](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/arc/) كائنات مع المراكز والأقطار والزوايا المُزودة.
1. حدد لون حد مختلف لكل قوس [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/).
1. أضف الأقواس إلى مجموعة Shapes في الرسم البياني.
1. أضف الـ [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) إلى فقرات الصفحة.
1. احفظ PDF باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Arc.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void AddArc(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 400.0);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Green()));

    auto arc1 = MakeObject<Arc>(100, 100, 95, 0, 90);
    arc1->get_GraphInfo()->set_Color(Color::get_GreenYellow());
    graph->get_Shapes()->Add(arc1);

    auto arc2 = MakeObject<Arc>(100, 100, 90, 70, 180);
    arc2->get_GraphInfo()->set_Color(Color::get_DarkBlue());
    graph->get_Shapes()->Add(arc2);

    auto arc3 = MakeObject<Arc>(100, 100, 85, 120, 210);
    arc3->get_GraphInfo()->set_Color(Color::get_Red());
    graph->get_Shapes()->Add(arc3);

    page->get_Paragraphs()->Add(graph);
    document->Save(outputFile);
}
```

## إنشاء رسم القوس المعبأ

يجمع المصدر بين قوس وقطاعات خطوط؛ الخط هو جزء من الرسم المعبأ المرفق.

1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وأضف صفحة.
1. أنشئ 400-بـ-400 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) بحد أخضر.
1. أضف [Arc](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/arc/) متمركز عند (100, 100) بنصف قطر 95 وزوايا 0 و 90.
1. عيّن FillColor إلى GreenYellow.
1. أضف [Line](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/line/) عبر النقاط الثلاث المقدمة وقم بتعيين FillColor الخاص به.
1. أضف الـ [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) إلى فقرات الصفحة.
1. احفظ PDF باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Arc.h>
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

void AddArcFilled(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 400.0);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Green()));

    auto arc = MakeObject<Arc>(100, 100, 95, 0, 90);
    arc->get_GraphInfo()->set_FillColor(Color::get_GreenYellow());
    graph->get_Shapes()->Add(arc);

    auto line = MakeObject<Line>(MakeArray<float>({195, 100, 100, 100, 100, 195}));
    line->get_GraphInfo()->set_FillColor(Color::get_GreenYellow());
    graph->get_Shapes()->Add(line);

    page->get_Paragraphs()->Add(graph);
    document->Save(outputFile);
}
```
