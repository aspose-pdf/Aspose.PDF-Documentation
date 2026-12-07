---
title: تعيين الصلاحيات على ملف PDF موجود في C++
linktitle: تعيين الصلاحيات على ملف PDF موجود
type: docs
weight: 40
url: /ar/cpp/set-privileges/
description: تعيين الصلاحيات على ملف PDF موجود في C++ باستخدام واجهة PdfFileSecurity في Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تعيين الصلاحيات على ملف PDF موجود باستخدام واجهة PdfFileSecurity
Abstract: قم بتعيين السماح بالطباعة وتعطيل النسخ باستخدام كلمات المرور النموذجية المقدمة. قم بتعيين مجموعة امتيازات للطباعة فقط باستخدام التحميل الزائد بدون معلمات كلمة المرور. تحقق من TrySetPrivilege واحفظ فقط عندما يُعيد true؛ وإلا اطبع تشخيصًا.
---

استخدام [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/) لهذه المهمة. الأمثلة أدناه تحتفظ بشفرة C++ الأصلية وخطوات مرجع API

## تعيين امتيازات PDF باستخدام كلمات المرور

تعيين السماح بالطباعة وتعطيل النسخ باستخدام كلمات المرور النموذجية المقدمة.

1. اضبط أعلام الأذونات باستخدام [DocumentPrivilege](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/).
1. أنشئ [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. طبّق امتيازات المستند باستخدام [PdfFileSecurity::SetPrivilege()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/setprivilege/).
1. احفظ ملف PDF الناتج باستخدام [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Save()`.
1. أغلق الواجهة باستخدام [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Close()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSecurity.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSecurity
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SetPdfPrivilegesWithPasswords(String inputFile, String outputFile)
{
    auto fileSecurity = MakeObject<PdfFileSecurity>();
    fileSecurity->BindPdf(inputFile);
    auto privilege = DocumentPrivilege::get_ForbidAll();
    privilege->set_AllowPrint(true);
    privilege->set_AllowCopy(false);
    fileSecurity->SetPrivilege(u"user_password", u"owner_password", privilege);
    fileSecurity->Save(outputFile);
    fileSecurity->Close();
}
} // namespace Facades::Examples::PDF_FileSecurity
```

## تعيين صلاحيات PDF بدون كلمات مرور

قم بتعيين مجموعة صلاحيات للطباعة فقط باستخدام التحميل الزائد دون معلمات كلمة المرور.

1. اضبط أعلام الأذونات باستخدام [DocumentPrivilege](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/).
1. أنشئ [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. طبّق امتيازات المستند باستخدام [PdfFileSecurity::SetPrivilege()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/setprivilege/).
1. احفظ ملف PDF الناتج باستخدام [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Save()`.
1. أغلق الواجهة باستخدام [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Close()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSecurity.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSecurity
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SetPdfPrivilegesWithoutPasswords(String inputFile, String outputFile)
{
    auto fileSecurity = MakeObject<PdfFileSecurity>();
    fileSecurity->BindPdf(inputFile);
    auto privilege = DocumentPrivilege::get_ForbidAll();
    privilege->set_AllowPrint(true);
    fileSecurity->SetPrivilege(privilege);
    fileSecurity->Save(outputFile);
    fileSecurity->Close();
}
} // namespace Facades::Examples::PDF_FileSecurity
```

## حاول ضبط صلاحيات PDF دون استثناء

تحقق من TrySetPrivilege واحفظ فقط عندما تُعيد true؛ وإلا اطبع تشخيصًا.

1. اضبط أعلام الأذونات باستخدام [DocumentPrivilege](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/).
1. أنشئ [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. حاول تحديث الإذن وتحقق من نتيجة [PdfFileSecurity::TrySetPrivilege()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/trysetprivilege/).
1. احفظ PDF باستخدام [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Save()` فقط بعد نجاح العملية.
1. أغلق الواجهة باستخدام [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Close()`.
1. اطبع النتائج أو رسائل التشخيص المعروضة في المثال.

```cpp
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSecurity.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSecurity
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void TrySetPdfPrivilegesWithoutException(String inputFile, String outputFile)
{
    auto fileSecurity = MakeObject<PdfFileSecurity>();
    fileSecurity->BindPdf(inputFile);
    auto privilege = DocumentPrivilege::get_ForbidAll();
    privilege->set_AllowPrint(true);
    if (fileSecurity->TrySetPrivilege(u"user_password", u"owner_password", privilege))
    {
        fileSecurity->Save(outputFile);
    }
    else
    {
        std::cout << "Setting privileges failed. Check passwords or document state." << std::endl;
    }
    fileSecurity->Close();
}
} // namespace Facades::Examples::PDF_FileSecurity
```
