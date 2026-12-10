---
title: إضافة خلفيات PDF في C++
linktitle: إضافة خلفيات
type: docs
weight: 20
url: /ar/cpp/add-backgrounds/
description: إضافة خلفيات صورة أو لون صلب إلى الصفحة الأولى من ملف PDF وتكوين شفافية الصورة باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: إنشاء عناصر خلفية PDF في C++
Abstract: أضف كائنات BackgroundArtifact إلى الصفحة الأولى من ملف PDF موجود. تستخدم الأمثلة تدفق صورة، وتعيّن شفافية الصورة إلى 0.5، أو تطبق لون خلفية DarkKhaki.
---

استخدام `BackgroundArtifact` لإضافة صورة أو لون صلب خلف محتوى الصفحة. جميع الأمثلة الثلاثة تعدِّل الصفحة 1. احرص على إبقاء تدفق الصورة نشطًا حتى يتم حفظ المستند.

يجب أن يحتوي ملف PDF المدخل على صفحة واحدة على الأقل. أعِدّ حزمة تطوير Aspose.PDF for C++ واستخدم مسار إخراج قابل للكتابة للأمثلة التي تحفظ ملف PDF.

## إضافة صورة خلفية

افتح الصورة كمجرى واستخدمها كخلفية للصفحة الأولى.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. افتح imageFile كمجرى ملف.
1. أنشئ [BackgroundArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/).
1. عيّن المجرى بـ [set_BackgroundImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/set_backgroundimage/).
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

#include <Aspose.PDF.Cpp/Artifacts/BackgroundArtifact.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>

void AddBackgroundImageToPdf(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto imageStream = System::IO::File::OpenRead(imageFile);
    auto artifact = MakeObject<BackgroundArtifact>();
    artifact->set_BackgroundImage(imageStream);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
    imageStream->Close();
}
```

## تعيين شفافية صورة الخلفية

إضافة خلفية الصورة مع شفافية مقدارها 0.5.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. افتح imageFile كدفق ملف وأنشئ a [BackgroundArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/).
1. عيّن صورته باستخدام [set_BackgroundImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/set_backgroundimage/).
1. عيّن الشفافية إلى 0.5 باستخدام [Artifact::set_Opacity()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/set_opacity/).
1. أضف العنصر إلى الصفحة الأولى باستخدام [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/BackgroundArtifact.h>

#include <system/io/file.h>
#include <system/io/file_stream.h>

using namespace System;
using namespace Aspose::Pdf;

void AddBackgroundImageWithOpacityToPdf(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto imageStream = System::IO::File::OpenRead(imageFile);
    auto artifact = MakeObject<BackgroundArtifact>();
    artifact->set_BackgroundImage(imageStream);
    artifact->set_Opacity(0.5);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## إضافة لون خلفية

إنشاء خلفية DarkKhaki باستخدام لون PDF مباشرةً.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [BackgroundArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/).
1. عيّن DarkKhaki من خلال [set_BackgroundColor()](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/set_backgroundcolor/) باستخدام [Color](https://reference.aspose.com/pdf/cpp/aspose.pdf/color/).
1. أضف العنصر إلى الصفحة الأولى باستخدام [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/BackgroundArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>

using namespace System;
using namespace Aspose::Pdf;

void AddBackgroundColorToPdf(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifact = MakeObject<BackgroundArtifact>();
    artifact->set_BackgroundColor(Color::get_DarkKhaki());
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## تم نقل دلائل الفحص والإزالة

<a id="remove-background-artifacts"></a>

انظر [إزالة الخلفيات](/pdf/ar/cpp/remove-backgrounds/) لهذه العملية.

## موضوعات ذات صلة بعناصر PDF

- [إزالة الخلفيات](/pdf/ar/cpp/remove-backgrounds/)
- [العمل مع عناصر PDF](/pdf/ar/cpp/artifacts/)
