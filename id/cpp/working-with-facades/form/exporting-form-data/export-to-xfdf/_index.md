---
title: Ekspor ke XFDF dalam C++
linktitle: Ekspor ke XFDF
type: docs
weight: 20
url: /id/cpp/export-to-xfdf/
description: Ekspor ke XFDF dalam C++ dengan Form facade di Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ekspor ke XFDF dengan Form Facade
Abstract: Ekspor data form yang terikat ke stream keluaran XFDF.
---

Gunakan [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) untuk tugas ini. Contoh-contoh di bawah ini mempertahankan kode C++ asli dan langkah-langkah Referensi API.

## Mengekspor XFDF

Ekspor data form yang terikat ke stream keluaran XFDF.

1. Buat [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Ikat input PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Tulis data XFDF dengan [Form::ExportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/exportxfdf/).
1. Gunakan stream output sebagai file data yang diekspor.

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
