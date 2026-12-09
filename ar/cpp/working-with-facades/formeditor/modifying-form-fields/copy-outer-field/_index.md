---
title: نسخ الحقل الخارجي في C++
linktitle: نسخ الحقل الخارجي
type: docs
weight: 30
url: /ar/cpp/copy-outer-field/
description: نسخ الحقل الخارجي في C++ باستخدام واجهة FormEditor في Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: نسخ الحقل الخارجي باستخدام واجهة FormEditor
Abstract: إنشاء ملف PDF هدف بصفحة واحدة جديدة ونسخ الاسم الأول من ملف PDF المصدر إليه.
---

استخدام [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) لهذه المهمة. الأمثلة أدناه تحتفظ بشفرة C++ الأصلية وخطوات مرجع API

## نسخ الحقل الخارجي

إنشاء ملف PDF هدف بصفحة واحدة جديدة ونسخ الاسم الأول من ملف PDF المصدر إليه.

1. أنشئ [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. أنشئ أو فتح [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وجهِّز صفحاته كما هو موضح.
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. انسخ الحقل من ملف PDF الآخر باستخدام [FormEditor::CopyOuterField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/copyouterfield/).
1. احفظ ملف PDF الناتج باستخدام [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CopyOuterField(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();

    document->get_Pages()->Add();
    document->Save(outputFile);

    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(outputFile);
    editor->CopyOuterField(inputFile, u"First Name", 1, 200, 600);
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
