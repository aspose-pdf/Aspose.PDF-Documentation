---
title: تعيين نص الحقل في C++
linktitle: تعيين نص الحقل
type: docs
weight: 30
url: /ar/cpp/set-field-script/
description: تعيين نص الحقل في C++ باستخدام الواجهة FormEditor في Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تعيين نص الحقل باستخدام واجهة FormEditor
Abstract: إضافة نص تنبيه إلى Script_Demo_Button، ثم استبداله بنص تنبيه ثانٍ
---

استخدام [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) لهذه المهمة. الأمثلة أدناه تحتفظ بشفرة C++ الأصلية وخطوات مرجع API

## تعيين سكريبت الحقل

إضافة نص تنبيه إلى Script_Demo_Button، ثم استبداله بنص تنبيه ثانٍ

1. أنشئ [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. أضف سكريبت حقل باستخدام [FormEditor::AddFieldScript()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/addfieldscript/).
1. استبدل سكريبت الحقل بـ [FormEditor::SetFieldScript()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/setfieldscript/).
1. احفظ ملف PDF الناتج باستخدام [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/).

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SetFieldScript(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->AddFieldScript(u"Script_Demo_Button", u"app.alert('Script 1 has been executed');");
    editor->SetFieldScript(u"Script_Demo_Button", u"app.alert('Script 2 has been executed');");
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
