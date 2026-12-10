---
title: ارسم أشكال المنحنيات PDF في C++
linktitle: إضافة منحنى
type: docs
weight: 30
url: /ar/cpp/add-curve/
description: ارسم منحنيات محددة ومملوءة من مصفوفات النقاط باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: إنشاء منحنيات PDF محددة ومملوءة باستخدام C++
Abstract: تعرف على كيفية إنشاء منحنى من مصفوفة الإحداثيات المقدمة في Aspose.PDF for C++. تطبيق أمثلة منفصلة لون حد أو لون تعبئة قبل حفظ PDF.
---

## ارسم منحنى محدد

1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وأضف صفحة.
1. أنشئ 400×200 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) بحد أخضر.
1. أنشئ [Curve](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/curve/) من القيم الثمانية للإحداثيات المُزودة.
1. اضبط لون الخط عبر [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/) وأضفه إلى الأشكال.
1. أضف الـ [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) إلى فقرات الصفحة.
1. احفظ PDF باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Curve.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void AddCurve(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 200.0);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Green()));

    auto curve1 = MakeObject<Curve>(MakeArray<float>({10, 10, 50, 60, 70, 10, 100, 120}));
    curve1->get_GraphInfo()->set_Color(Color::get_GreenYellow());
    graph->get_Shapes()->Add(curve1);

    page->get_Paragraphs()->Add(graph);
    document->Save(outputFile);
}
```

## ارسم منحنىً مملوءًا

1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وأضف صفحة.
1. أنشئ 400×200 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) بحد أخضر.
1. أنشئ [Curve](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/curve/) من مصفوفة الإحداثيات المقدمة.
1. عيّن FillColor إلى GreenYellow وأضف المنحنى إلى Shapes.
1. أضف الـ [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) إلى فقرات الصفحة.
1. احفظ PDF باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Curve.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void AddCurveFilled(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 200.0);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Green()));

    auto curve1 = MakeObject<Curve>(MakeArray<float>({10, 10, 50, 60, 70, 10, 100, 120}));
    curve1->get_GraphInfo()->set_FillColor(Color::get_GreenYellow());
    graph->get_Shapes()->Add(curve1);

    page->get_Paragraphs()->Add(graph);
    document->Save(outputFile);
}
```
