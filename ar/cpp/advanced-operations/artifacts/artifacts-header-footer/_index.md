---
title: إضافة عناصر رأس وتذييل PDF في C++
linktitle: إضافة رؤوس وتذييلات
type: docs
weight: 70
url: /ar/cpp/artifacts-header-footer/
description: إضافة عناصر رأس وتذييل مصممة إلى الصفحة الأولى من PDF باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: إضافة نص رأس وتذييل PDF مركّز في C++
Abstract: استخدم HeaderArtifact و FooterArtifact لإضافة نص مركّز إلى الصفحة 1. كلا المثالين يستخدمان خط Arial بحجم 14 نقطة ولون أزرق Navy.
---

استخدام `HeaderArtifact` و `FooterArtifact` لإضافة نص متحرك كعناصر صفحات. كل مثال يعدّل الصفحة الأولى فقط ويتطلب توفر خط Arial.

يجب أن يحتوي ملف PDF المدخل على صفحة واحدة على الأقل. أعِدّ حزمة تطوير Aspose.PDF for C++ واستخدم مسار إخراج قابل للكتابة للأمثلة التي تحفظ ملف PDF.

## إضافة عنصر رأس

أضف النص المركزي Sample Header إلى الصفحة الأولى.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [HeaderArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerartifact/) وضع نصه.
1. اضبط [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) بخط Arial، بحجم 14، ونص بلون navy.
1. اضبط [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) محاذاة أفقية إلى المركز.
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

#include <Aspose.PDF.Cpp/Artifacts/HeaderArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

void AddHeaderArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifact = MakeObject<HeaderArtifact>();
    artifact->set_Text(u"Sample Header");
    artifact->get_TextState()->set_FontSize(14);
    artifact->get_TextState()->set_Font(Aspose::Pdf::Text::FontRepository::FindFont(u"Arial"));
    artifact->get_TextState()->set_ForegroundColor(Color::get_Navy());
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Center);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## إضافة عنصر تذييل

إضافة النص الوسطي Sample Footer إلى الصفحة الأولى.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [FooterArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/footerartifact/) وضع نصه.
1. اضبط [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) بخط Arial، بحجم 14، ونص بلون navy.
1. اضبط [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) محاذاة أفقية إلى المركز.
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

#include <Aspose.PDF.Cpp/Artifacts/FooterArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

void AddFooterArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifact = MakeObject<FooterArtifact>();
    artifact->set_Text(u"Sample Footer");
    artifact->get_TextState()->set_FontSize(14);
    artifact->get_TextState()->set_Font(Aspose::Pdf::Text::FontRepository::FindFont(u"Arial"));
    artifact->get_TextState()->set_ForegroundColor(Color::get_Navy());
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Center);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## تم نقل دلائل الفحص والإزالة

<a id="delete-header-and-footer-artifacts"></a>

انظر [إزالة رؤوس وتذييلات](/pdf/ar/cpp/remove-headers-footers/) لهذه العملية.

## موضوعات ذات صلة بعناصر PDF

- [إزالة رؤوس وتذييلات](/pdf/ar/cpp/remove-headers-footers/)
- [العمل مع عناصر PDF](/pdf/ar/cpp/artifacts/)
