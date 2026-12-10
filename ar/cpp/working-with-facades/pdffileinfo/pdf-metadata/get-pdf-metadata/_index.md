---
title: احصل على بيانات تعريف PDF في C++
linktitle: احصل على بيانات تعريف PDF
type: docs
weight: 20
url: /ar/cpp/get-pdf-metadata/
description: احصل على بيانات تعريف PDF في C++ باستخدام واجهة PdfFileInfo في Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: احصل على بيانات تعريف PDF باستخدام واجهة PdfFileInfo
Abstract: اطبع معلومات المستند، وعلامات حالة الملف، وقيمة بيانات تعريف المراجع المخصصة عند توفرها.
---

استخدام [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) لهذه المهمة. الأمثلة أدناه تحتفظ بشفرة C++ الأصلية وخطوات مرجع API

## احصل على بيانات تعريف PDF

اطبع معلومات المستند، وعلامات حالة الملف، وقيمة بيانات تعريف المراجع المخصصة عند توفرها.

1. أنشئ [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) مع مسار PDF الإدخال.
1. اقرأ الموضوع من خلال [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/).
1. اقرأ العنوان من خلال [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/).
1. اقرأ الكلمات المفتاحية من خلال [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/).
1. اقرأ المنشئ من خلال [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/).
1. اقرأ تاريخ الإنشاء من خلال [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/).
1. اقرأ تاريخ التعديل من خلال [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/).
1. القراءة هو ملف PDF عبر [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/).
1. القراءة مشفر عبر [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/).
1. القراءة لديها كلمة مرور مفتوحة عبر [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/).
1. القراءة لديها كلمة مرور تحرير عبر [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/).
1. القراءة لديها مجموعة عبر [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/).
1. اقرأ بيانات تعريف مخصصة مع [PdfFileInfo::GetMetaInfo()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getmetainfo/).
1. أغلق الواجهة باستخدام [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()`.
1. اطبع النتائج أو رسائل التشخيص المعروضة في المثال.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_FileInfo
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetPdfMetadata(String inputFile)
{
    auto pdfInfo = MakeObject<PdfFileInfo>(inputFile);
    std::cout << "Subject: " << pdfInfo->get_Subject() << std::endl;
    std::cout << "Title: " << pdfInfo->get_Title() << std::endl;
    std::cout << "Keywords: " << pdfInfo->get_Keywords() << std::endl;
    std::cout << "Creator: " << pdfInfo->get_Creator() << std::endl;
    std::cout << "Creation Date: " << pdfInfo->get_CreationDate() << std::endl;
    std::cout << "Modification Date: " << pdfInfo->get_ModDate() << std::endl;
    std::cout << "Is Valid PDF: " << pdfInfo->get_IsPdfFile() << std::endl;
    std::cout << "Is Encrypted: " << pdfInfo->get_IsEncrypted() << std::endl;
    std::cout << "Has Open Password: " << pdfInfo->get_HasOpenPassword() << std::endl;
    std::cout << "Has Edit Password: " << pdfInfo->get_HasEditPassword() << std::endl;
    std::cout << "Is Portfolio: " << pdfInfo->get_HasCollection() << std::endl;
    auto reviewer = pdfInfo->GetMetaInfo(u"Reviewer");
    std::cout << "Reviewer: " << (reviewer.IsNullOrEmpty() ? u"No Reviewer metadata found." : reviewer) << std::endl;
    pdfInfo->Close();
}
} // namespace  Facades::Examples::PDF_FileInfo
```
