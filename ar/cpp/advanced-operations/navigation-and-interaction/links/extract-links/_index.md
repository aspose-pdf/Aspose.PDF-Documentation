---
title: استخراج روابط PDF في C++
linktitle: استخراج الروابط
type: docs
weight: 30
url: /ar/cpp/extract-links/
description: قراءة مواقع التعليقات التوضيحية للروابط واستخراج عناوين URI للوجهات الويب من الصفحة الأولى لملف PDF باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: قراءة مستطيلات روابط PDF والوجهات الويب في C++
Abstract: فحص كائنات LinkAnnotation على الصفحة الأولى باستخدام Aspose.PDF for C++. مثال واحد يطبع مواقع الروابط، بينما يُرشّح كائنات GoToURIAction ويطبع وجهاتها على الويب.
---

هذه الأمثلة للقراءة فقط تفحص الصفحة الأولى وتطبع النتائج. لا تقوم بمسح جميع الصفحات أو حفظ PDF معدل.

قم بتكوين Aspose.PDF for C++ SDK قبل تشغيل هذه الأمثلة. تحتفظ المقاطع البرمجية بملفات الإدراج الأصلية، ومعاملات الدوال، والإحداثيات، وإعدادات الإجراءات، مع حذف رأس مُشغّل المشروع.

## اقرأ مواقع التعليقات التوضيحية للارتباط

افحص الصفحة 1 واطبع فهرس الصفحة ومستطيل كل تعليق توضيحي للارتباط. لا يُستخرج هذا المثال النص الظاهر للارتباط.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. مرّ على الصفحة الأولى [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. صفِّ حسب [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) وحوّل الكائنات المطابقة إلى [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/).
1. اطبع فهرس الصفحة والمستطيل من كل [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LinkAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void ExtractLinkAnnotation(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (const auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Link && System::ExplicitCast<LinkAnnotation>(annotation)) {
            auto linkAnnotation = System::ExplicitCast<LinkAnnotation>(annotation);
            std::cout << "Page: " << linkAnnotation->get_PageIndex()
            << ", location: " << linkAnnotation->get_Rect()->ToString() << std::endl;
        }
    }
}
```

## استخراج وجهات الويب

افحص روابط الصفحة 1 واطبع فقط تلك التي يكون الإجراء الخاص بها GoToURIAction، بما في ذلك كل URI ورقم الصفحة.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. صفِّ الصفحة الأولى [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) لكل [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/) الكائنات.
1. تحقق وحوّل الإجراء إلى [GoToURIAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotouriaction/).
1. اطبع الـ URI من [get_URI()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotouriaction/get_uri/) و مؤشر صفحة الرابط.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LinkAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToURIAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void ExtractHyperlinks(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (const auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Link && System::ExplicitCast<LinkAnnotation>(annotation)) {
            auto linkAnnotation = System::ExplicitCast<LinkAnnotation>(annotation);
            if (System::ExplicitCast<GoToURIAction>(linkAnnotation->get_Action())) {
                auto action = System::ExplicitCast<GoToURIAction>(linkAnnotation->get_Action());
                std::cout << "Page " << linkAnnotation->get_PageIndex() << ", URI:" << action->get_URI() << std::endl;
            }
        }
    }
}
```
