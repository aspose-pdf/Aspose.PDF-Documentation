---
title: حذف الصور من PDF في C++
linktitle: حذف الصور
type: docs
weight: 20
url: /ar/cpp/delete-images-from-pdf-file/
description: احذف المورد الأول للصورة من الصفحة الأولى لملف PDF باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: إزالة مورد صورة مدمج من PDF في C++
Abstract: تعرف على كيفية حذف مورد صورة من صفحة PDF باستخدام Aspose.PDF for C++. يزيل المثال الصورة الأولى من الصفحة الأولى ويحفظ المستند المعدل.
---

احذف المورد الأول للصورة من الصفحة الأولى لملف PDF باستخدام Aspose.PDF for C++.

## حذف المورد الأول للصورة

يجب أن يحتوي ملف PDF على الصفحة 1 وعلى الأقل مورد صورة واحد على تلك الصفحة. هذا المثال لا يتنقل عبر كل صفحة أو صورة.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. حدد الصفحة 1 واسترجعها [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/).
1. استدعِ [Delete(1)](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/) على مجموعة الصور.
1. احفظ PDF باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void DeleteImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->Delete(1);
    document->Save(outputFile);
}
```
