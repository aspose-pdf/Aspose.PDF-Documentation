---
title: رسم أشكال دوائر PDF في C++
linktitle: إضافة دائرة
type: docs
weight: 20
url: /ar/cpp/add-circle/
description: أضف دائرة ذات حد أو دائرة مملوءة بالنص إلى رسم PDF باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: ارسم وضع تسمية للدوائر المملوءة في PDF باستخدام C++
Abstract: تعلم كيفية إنشاء أشكال دوائر في رسم PDF باستخدام Aspose.PDF for C++. توضح الأمثلة تعيين ألوان الحدود والتعبئة وإرفاق تسمية نصية بدائرة مملوءة.
---

## ارسم دائرة ذات حد

1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وأضف صفحة.
1. أنشئ 400×200 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) بحد أخضر.
1. أنشئ [Circle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/circle/) متمركز عند (100, 100) بنصف قطر 40.
1. اضبط لون الحد إلى GreenYellow وأضفه إلى Shapes.
1. أضف الـ [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) إلى فقرات الصفحة.
1. احفظ PDF باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Circle.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void AddCircle(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 200.0);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Green()));

    auto circle = MakeObject<Circle>(100, 100, 40);
    circle->get_GraphInfo()->set_Color(Color::get_GreenYellow());
    graph->get_Shapes()->Add(circle);

    page->get_Paragraphs()->Add(graph);
    document->Save(outputFile);
}
```

## ارسم دائرة مملوءة بالنص

1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وأضف صفحة.
1. أنشئ 400×200 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) بحد أخضر.
1. أنشئ [Circle](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/circle/) وتهيئ حدوده وملئه من خلال [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/).
1. عيّن [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) يحتوي على دائرة إلى الشكل.
1. أضف الدائرة إلى الأشكال.
1. أضف الـ [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) إلى فقرات الصفحة.
1. احفظ PDF باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Circle.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;
using namespace Aspose::Pdf::Text;

void AddCircleFilled(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 200.0);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Green()));

    auto circle = MakeObject<Circle>(100, 100, 40);
    circle->get_GraphInfo()->set_Color(Color::get_GreenYellow());
    circle->get_GraphInfo()->set_FillColor(Color::get_Green());
    circle->set_Text(MakeObject<TextFragment>(u"Circle"));
    graph->get_Shapes()->Add(circle);

    page->get_Paragraphs()->Add(graph);
    document->Save(outputFile);
}
```
