---
title: إزالة PDF Form XObjects في C++
linktitle: إزالة Form XObjects
type: docs
weight: 70
url: /ar/cpp/remove-form/
description: إزالة جميع Form XObjects أو موارد Typewriter المحددة من الصفحة الأولى لـ PDF باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: حذف موارد Page Form XObject باستخدام C++
Abstract: تعلم كيفية مسح أو حذف موارد صفحة Form XObject بشكل انتقائي باستخدام Aspose.PDF for C++. تقوم هذه الأمثلة بالعمل على مجموعة موارد الصفحة الأولى بدلاً من حذف حقول AcroForm التفاعلية.
---

## مسح Form XObjects للصفحة الأولى

يزيل هذا جميع موارد Form XObject في الصفحة 1، بما في ذلك أي منها لا يمثل حقول نموذج تفاعلية.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. استرجاع [XFormCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/xformcollection/) من موارد الصفحة 1.
1. استدعِ Clear() على المجموعة.
1. احفظ PDF باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>


using namespace System;
using namespace Aspose::Pdf;

void RemoveAllForms(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto forms = document->get_Pages()->idx_get(1)->get_Resources()->get_Forms();
    forms->Clear();
    document->Save(outputFile);
}
```

## إزالة كائنات Typewriter المتطابقة

جمع الأسماء قبل الحذف يمنع تغيير المجموعة أثناء تعدادها. لحذف حقل AcroForm بالاسم، استخدم دليل Modify AcroForm guide.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. عدّد [XForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/) الموارد في الصفحة 1.
1. اجمع أسماء الموارد عندما يكون IT من نوع Typewriter والنوع الفرعي Form.
1. احذف الأسماء المجمعة من [XFormCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/xformcollection/).
1. احفظ PDF باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void RemoveSpecifiedForm(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto forms = document->get_Pages()->idx_get(1)->get_Resources()->get_Forms();
    std::vector<String> formNames;
    for (auto& form : forms)
    {
        if (String(u"Typewriter") == form->get_IT() && String(u"Form") == form->get_Subtype())
        {
            formNames.push_back(forms->GetFormName(form));
        }
    }
    for (auto& formName : formNames)
    {
        forms->Delete(formName);
    }
    document->Save(outputFile);
}
```
