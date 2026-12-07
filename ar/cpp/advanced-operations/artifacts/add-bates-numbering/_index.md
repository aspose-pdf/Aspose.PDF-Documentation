---
title: إضافة ترقيم Bates إلى PDF في C++
linktitle: إضافة ترقيم Bates
type: docs
weight: 10
url: /ar/cpp/add-bates-numbering/
description: تطبيق ترقيم Bates المكوَّن من ستة أرقام عبر واجهات برمجة التطبيقات المباشرة أو تقسيم الصفحات باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تطبيق معرفات Bates المتسلسلة إلى صفحات PDF في C++
Abstract: قم بتكوين كائن BatesNArtifact مشترك وتطبيقه باستخدام AddBatesNumbering أو AddPagination. تقوم كل أمثلة C++ المقدمة بإضافة صفحتين فارغتين قبل ترقيم جميع صفحات المستند.
---

يُخصص ترقيم Bates معرفات متسلسلة للصفحات. تقوم كل أمثلة الإضافة في C++ بإضافة صفحتين فارغتين إلى المستند المُدخل قبل ترقيم مجموعة الصفحات بالكامل. هذا السلوك يختلف عن أمثلة Python التي تقوم بترقيم الصفحات الموجودة.

المساعد المشترك يضبط ستة أرقام بدءًا من `000001`, بدون بادئة أو لاحقة، وموقع أسفل-يمين. احفظه ك `bates-artifact.h` بجانب أي مثال إضافي. قم بتهيئة SDK واختر مسار إخراج قابل للكتابة.

## إعداد كائن Bates المشترك

احفظ المساعد التالي باسم bates-artifact.h بجانب أمثلة الإضافة. يضبط ستة أرقام تبدأ من 1، جميع الصفحات حتى نهاية المستند، بدون بادئة أو لاحقة، محاذاة أسفل اليمين، وهوامش صريحة.

1. أنشئ [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/).
1. حدد نطاق صفحاته ومجموعته الفرعية باستخدام [PaginationArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/paginationartifact/) الخصائص.
1. حدد عدد الأرقام، رقم البداية، البادئة، واللاحقة على [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/).
1. اضبط المحاذاة والهوامش عبر [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) الخصائص.

```cpp
#pragma once
#include <Aspose.PDF.Cpp/Artifacts/BatesNArtifact.h>
#include <Aspose.PDF.Cpp/Artifacts/Pagination/Subset.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>

inline System::SharedPtr<Aspose::Pdf::BatesNArtifact> CreateBatesArtifact()
{
    using namespace Aspose::Pdf;
    auto artifact = System::MakeObject<BatesNArtifact>();
    artifact->set_StartPage(1);
    artifact->set_EndPage(0);
    artifact->set_Subset(Subset::All);
    artifact->set_NumberOfDigits(6);
    artifact->set_StartNumber(1);
    artifact->set_Prefix(u"");
    artifact->set_Suffix(u"");
    artifact->set_ArtifactVerticalAlignment(VerticalAlignment::Bottom);
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Right);
    artifact->set_RightMargin(72);
    artifact->set_LeftMargin(72);
    artifact->set_TopMargin(36);
    artifact->set_BottomMargin(36);
    return artifact;
}
```

## إضافة ترقيم باتس مباشرة

إلحاق صفحتين فارغتين وتطبيق قطعة Bates المشتركة على صفحات المستند.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. ألحق صفحتين بـ [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. استدعِ CreateBatesArtifact() للحصول على الإعداد المُكوَّن [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/).
1. طبقها باستخدام [PageCollectionExtensions::AddBatesNumbering()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollectionextensions/addbatesnumbering/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include "bates-artifact.h"
#include <Aspose.PDF.Cpp/Artifacts/Pagination/PageCollectionExtensions.h>

void AddBatesNArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 0; i < 2; ++i) {
        document->get_Pages()->Add();
    }
    auto artifact = CreateBatesArtifact();
    PageCollectionExtensions::AddBatesNumbering(document->get_Pages(), artifact);
    document->Save(outputFile);
}
```

## إضافة ترقيم Bates من خلال الترقيم

استخدم نفس المساعد، ولكن مرّر كائن Bates في مجموعة من كائنات PaginationArtifact إلى AddPagination().

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. ألحق صفحتين بـ [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. استدعِ CreateBatesArtifact() وأضف النتيجة إلى قائمة من [PaginationArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/paginationartifact/) الكائنات.
1. استدعِ [PageCollectionExtensions::AddPagination()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollectionextensions/addpagination/) لمجموعة صفحات المستند.
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include "bates-artifact.h"
#include <Aspose.PDF.Cpp/Artifacts/Pagination/PageCollectionExtensions.h>
#include <Aspose.PDF.Cpp/Artifacts/PaginationArtifact.h>
#include <system/collections/list.h>

void AddBatesNArtifactPagination(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 0; i < 2; ++i) {
        document->get_Pages()->Add();
    }
    auto artifact = CreateBatesArtifact();
    auto artifacts = MakeObject<System::Collections::Generic::List<SharedPtr<PaginationArtifact>>>();
    artifacts->Add(artifact);
    PageCollectionExtensions::AddPagination(document->get_Pages(), artifacts);
    document->Save(outputFile);
}
```

## تم نقل دلائل الفحص والإزالة

<a id="delete-bates-numbering"></a>

انظر [إزالة ترقيم Bates](/pdf/ar/cpp/remove-bates-numbering/) لهذه العملية.

## موضوعات ذات صلة بعناصر PDF

- [إزالة ترقيم Bates](/pdf/ar/cpp/remove-bates-numbering/)
- [العمل مع عناصر PDF](/pdf/ar/cpp/artifacts/)
