---
title: تصدير إلى XFDF في C++
linktitle: تصدير إلى XFDF
type: docs
weight: 20
url: /ar/cpp/export-to-xfdf/
description: تصدير إلى XFDF في C++ مع واجهة Form في Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تصدير إلى XFDF مع واجهة Form
Abstract: تصدير بيانات Form المرتبطة إلى تدفق إخراج XFDF.
---

استخدام [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) لهذه المهمة. الأمثلة أدناه تحتفظ بشفرة C++ الأصلية وخطوات مرجع API

## تصدير XFDF

تصدير بيانات Form المرتبطة إلى تدفق إخراج XFDF.

1. أنشئ [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. اكتب بيانات XFDF باستخدام [Form::ExportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/exportxfdf/).
1. استخدم الدفق الخارج كملف البيانات المُصدَّر.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Form
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Form = Aspose::Pdf::Facades::Form;

void ExportXfdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    auto outputStream = System::IO::File::Create(outputFile);

    form->Facade::BindPdf(inputFile);
    form->ExportXfdf(outputStream);
}
} // namespace Facades::Examples::PDF_Form
```
