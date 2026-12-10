---
title: رسم إهليلجات PDF في C++
linktitle: إضافة إهليلج
type: docs
weight: 60
url: /ar/cpp/add-ellipse/
description: إنشاء إهليلجات ذات حدود ومملوءة مع تسمية نصية باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: رسم، تعبئة، وتسمية أشكال الإهليلج في PDF باستخدام C++
Abstract: تعلم كيفية إضافة أشكال الإهليلج وتكوين ألوانها في Aspose.PDF for C++. تتضمن الصفحة مثالًا لمخطط يحتوي على تسمية نصية، وإهليلجات مملوءة متداخلة، وعينة منفصلة لتعطيل تنسيق النص.
---

## رسم إهليلجات وتسمية شكل واحد

1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وأضف صفحة.
1. أنشئ 400-بـ-400 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) بحد أخضر.
1. أنشئ اثنين [Ellipse](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/ellipse/) الكائنات باستخدام المواقع والأبعاد المُزوَّدة.
1. اضبط ألوان الخط الخاصة بهم.
1. عيّن [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) احتواء إهليلج إلى الشكل الأول.
1. أضف الشكلين إلى الرسم البياني.
1. أضف الـ [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) إلى فقرات الصفحة.
1. احفظ PDF باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Ellipse.h>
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

void AddEllipse(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 400.0);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Green()));

    auto ellipse1 = MakeObject<Ellipse>(150, 100, 120, 60);
    ellipse1->get_GraphInfo()->set_Color(Color::get_GreenYellow());
    ellipse1->set_Text(MakeObject<TextFragment>(u"Ellipse"));
    graph->get_Shapes()->Add(ellipse1);

    auto ellipse2 = MakeObject<Ellipse>(50, 50, 18, 300);
    ellipse2->get_GraphInfo()->set_Color(Color::get_DarkRed());
    graph->get_Shapes()->Add(ellipse2);

    page->get_Paragraphs()->Add(graph);
    document->Save(outputFile);
}
```

## ارسم إهليلجات مملوءة

1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وأضف صفحة.
1. أنشئ 400-بـ-400 [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) بحد أخضر.
1. أنشئ اثنين [Ellipse](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/ellipse/) الكائنات.
1. اضبط قيم FillColor الخاصة بها إلى GreenYellow و DarkRed.
1. أضف الإهليلجات إلى Shapes.
1. أضف الـ [Graph](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/graph/) إلى فقرات الصفحة.
1. احفظ PDF باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Ellipse.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Drawing;

void CreateEllipseFilled(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto graph = MakeObject<Graph>(400.0, 400.0);
    graph->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Green()));

    auto ellipse1 = MakeObject<Ellipse>(100, 100, 120, 180);
    ellipse1->get_GraphInfo()->set_FillColor(Color::get_GreenYellow());
    graph->get_Shapes()->Add(ellipse1);

    auto ellipse2 = MakeObject<Ellipse>(200, 150, 180, 120);
    ellipse2->get_GraphInfo()->set_FillColor(Color::get_DarkRed());
    graph->get_Shapes()->Add(ellipse2);

    page->get_Paragraphs()->Add(graph);
    document->Save(outputFile);
}
```
