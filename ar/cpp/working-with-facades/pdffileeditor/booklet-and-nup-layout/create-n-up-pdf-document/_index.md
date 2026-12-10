---
title: إنشاء مستند PDF N‑Up في C++
linktitle: إنشاء مستند PDF N‑Up
type: docs
weight: 10
url: /ar/cpp/create-n-up-pdf-document/
description: إنشاء مستند PDF N‑Up في C++ باستخدام واجهة PdfFileEditor في Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: إنشاء مستند PDF N‑Up باستخدام واجهة PdfFileEditor
Abstract: إنشاء مخرجات N‑up باستخدام تخطيط 2 × 2. إنشاء مستند N‑up بحجم 2 × 2 وطباعة رسالة فشل إذا أعاد MakeNUp القيمة false.
---

استخدام [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) لهذه المهمة. الأمثلة أدناه تحتفظ بشفرة C++ الأصلية وخطوات مرجع API

## إنشاء مستند PDF بنمط N-up

إنشاء مخرجات N-up باستخدام تخطيط 2 × 2.

1. أنشئ [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. أنشئ مخرجات N-up باستخدام [PdfFileEditor::MakeNUp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/makenup/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CreateNupPdfDocument(String inputFile, String outputFile)
{
    auto nupMaker = MakeObject<PdfFileEditor>();
    nupMaker->MakeNUp(inputFile, outputFile, 2, 2);
}
} // namespace  Facades::Examples::PDF_FileEditor
```

## حاول إنشاء مستند PDF بصيغة N-up

إنشاء مستند N-up بمقاس 2×2 وطباعة رسالة فشل إذا أرجعت الدالة MakeNUp القيمة false.

1. أنشئ [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. أنشئ مخرجات N-up باستخدام [PdfFileEditor::MakeNUp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/makenup/).
1. اطبع النتائج أو رسائل التشخيص المعروضة في المثال.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <iostream>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void TryCreateNupPdfDocument(String inputFile, String outputFile)
{
    auto nupMaker = MakeObject<PdfFileEditor>();
    if (!nupMaker->MakeNUp(inputFile, outputFile, 2, 2))
    {
        std::cout << "Failed to create N-Up PDF document." << std::endl;
    }
}
} // namespace  Facades::Examples::PDF_FileEditor
```
