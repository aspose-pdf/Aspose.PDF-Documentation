---
title: تصدير إلى FDF في C++
linktitle: تصدير إلى FDF
type: docs
weight: 10
url: /ar/cpp/export-to-fdf/
description: تصدير إلى FDF في C++ باستخدام واجهة Form في Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تصدير إلى FDF باستخدام واجهة Form
Abstract: تصدير بيانات Form المرتبطة إلى تدفق إخراج FDF
---

استخدام [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) لهذه المهمة. الأمثلة أدناه تحتفظ بشفرة C++ الأصلية وخطوات مرجع API

## تصدير FDF

تصدير بيانات Form المرتبطة إلى تدفق إخراج FDF

1. أنشئ [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. كتابة بيانات FDF باستخدام [Form::ExportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/exportfdf/).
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

void ExportFdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    auto outputStream = System::IO::File::Create(outputFile);

    form->Facade::BindPdf(inputFile);
    form->ExportFdf(outputStream);
}
} // namespace Facades::Examples::PDF_Form
```
