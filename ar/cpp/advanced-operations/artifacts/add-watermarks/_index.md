---
title: إضافة كائنات علامة مائية PDF في C++
linktitle: إضافة علامات مائية
type: docs
weight: 30
url: /ar/cpp/add-watermarks/
description: إضافة عنصر علامة مائية نصية منسقة إلى الصفحة الأولى من PDF باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: وضع عنصر علامة مائية نصية منسقة في C++
Abstract: إنشاء WatermarkArtifact مركزي مع نص Arial غامق، وتدوير بزاوية 60 درجة، وشفافية 0.2. يضع المثال C++ هذا العنصر خلف محتوى الصفحة الأولى.
---

استخدام `WatermarkArtifact` لإضافة علامة مائية نصية إلى الصفحة 1. يستخدم المثال خط Arial، لذا اجعل هذا الخط متاحًا للتطبيق.

يجب أن يحتوي ملف PDF المدخل على صفحة واحدة على الأقل. أعِدّ حزمة تطوير Aspose.PDF for C++ واستخدم مسار إخراج قابل للكتابة للأمثلة التي تحفظ ملف PDF.

## إضافة علامة مائية نصية

أنشئ علامة مائية مُركزَة بخط Arial غامق بحجم 72 نقطة ولون نص BlueViolet، مع دوران بزاوية 60 درجة، وشفافية 0.2. يضع IsBackground العلامة خلف محتوى الصفحة.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. اضبط [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) مع Arial، الحجم، اللون، ونمط عريض.
1. أنشئ [WatermarkArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/watermarkartifact/) وضع نصه وحالته باستخدام [Artifact::SetTextAndState()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/settextandstate/).
1. حدد المحاذاة الأفقية والرأسية على [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/).
1. حدد الدوران والشفافية والخاصية IsBackground على [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/).
1. أضف العنصر إلى الصفحة الأولى باستخدام [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <Aspose.PDF.Cpp/Artifacts/WatermarkArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

void AddWatermarkArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto state = MakeObject<Aspose::Pdf::Text::TextState>();
    state->set_FontSize(72);
    state->set_ForegroundColor(Color::get_BlueViolet());
    state->set_FontStyle(Aspose::Pdf::Text::FontStyles::Bold);
    state->set_Font(Aspose::Pdf::Text::FontRepository::FindFont(u"Arial"));
    auto artifact = MakeObject<WatermarkArtifact>();
    artifact->SetTextAndState(u"WATERMARK", state);
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Center);
    artifact->set_ArtifactVerticalAlignment(VerticalAlignment::Center);
    artifact->set_Rotation(60);
    artifact->set_Opacity(0.2);
    artifact->set_IsBackground(true);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## تم نقل دلائل الفحص والإزالة

<a id="read-watermark-text-and-bounds"></a>

انظر [استخراج تفاصيل العلامة المائية](/pdf/ar/cpp/extract-watermarks/) لهذه العملية.

<a id="delete-watermark-artifacts"></a>

انظر [إزالة العلامات المائية](/pdf/ar/cpp/remove-watermarks/) لهذه العملية.

## موضوعات ذات صلة بعناصر PDF

- [استخراج تفاصيل العلامة المائية](/pdf/ar/cpp/extract-watermarks/)
- [إزالة العلامات المائية](/pdf/ar/cpp/remove-watermarks/)
- [العمل مع عناصر PDF](/pdf/ar/cpp/artifacts/)
