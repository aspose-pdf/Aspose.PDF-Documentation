---
title: إضافة إجراءات إرسال نماذج PDF في C++
linktitle: نشر النماذج
type: docs
weight: 60
url: /ar/cpp/posting-form/
description: إضافة زر إرسال أو تكوين SubmitFormAction صريح في ملف PDF باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تكوين أزرار إرسال PDF وأهداف الإرسال في C++
Abstract: تعلم كيفية إضافة عناصر تحكم إرسال النموذج باستخدام Aspose.PDF for C++. يستخدم مثال واحد FormEditor، بينما يرفق مثال آخر SubmitFormAction بحقل زر.
---

إضافة زر إرسال أو تكوين SubmitFormAction صريح في ملف PDF باستخدام Aspose.PDF for C++.

## إضافة زر إرسال باستخدام FormEditor

عنوان localhost هو هدف إرسال تجريبي. إنشاء ملف PDF لا يرسل النموذج؛ الإرسال يعتمد على التفعيل في عارض PDF يدعم ذلك وعلى نقطة نهاية متاحة.

1. أنشئ [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) مع مسارات الإدخال والإخراج.
1. استدعِ [AddSubmitBtn()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) مع اسم الزر، الصفحة 1، التسمية التوضيحية، عنوان URL الهدف، والمستطيل.
1. احفظ ملف PDF المعدل.

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>

using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::FormEditor;
void AddSubmitButton(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>(inputFile, outputFile);
    editor->AddSubmitBtn(String(u"submitbutton"), 1, String(u"Submit"),
        String(u"http://localhost/testing/show"), 100, 450, 150, 475);
    editor->Save();
}
```

## إرفاق إجراء إرسال إلى زر

المثال يحتفظ http://localhost:3000/submit ككنقطة نهاية عينة محلية. قم بتكييفها مع التطبيق المستقبل؛ لا يبدأ المقتطف خادمًا ولا يقوم بأي إرسال.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [SubmitFormAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/submitformaction/) وقم بتعيين عنوان URL الخاص به عبر [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/).
1. اضبط علامتي ExportFormat و SubmitCoordinates.
1. أنشئ [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) في الصفحة 1، قم بتعيين اسمه وتعليقه، وعيّن OnActivated.
1. أضف الزر إلى [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) في الصفحة 1.
1. احفظ PDF باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/RadioButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/SubmitFormAction.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>

#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Forms;


void AddSubmitAction(String inputFile, String outputFile)
{

    auto document = MakeObject<Document>(inputFile);
    auto submitAction = MakeObject<SubmitFormAction>();
    submitAction->set_Url(MakeObject<FileSpecification>(String(u"http://localhost:3000/submit")));
    submitAction->set_Flags(SubmitFormAction::ExportFormat | SubmitFormAction::SubmitCoordinates);

    auto submitButton = MakeObject<ButtonField>(
        document->get_Pages()->idx_get(1),
        MakeObject<Aspose::Pdf::Rectangle>(10, 10, 100, 40));
    submitButton->set_PartialName(String(u"SubmitButton"));
    submitButton->set_Value(String(u"Submit"));
    submitButton->set_OnActivated(submitAction);

    document->get_Form()->Add(submitButton, 1);
    document->Save(outputFile);
}
```
