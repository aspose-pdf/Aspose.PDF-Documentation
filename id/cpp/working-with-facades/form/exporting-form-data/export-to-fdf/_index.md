---
title: Ekspor ke FDF dalam C++
linktitle: Ekspor ke FDF
type: docs
weight: 10
url: /id/cpp/export-to-fdf/
description: Ekspor ke FDF dalam C++ dengan Form facade di Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ekspor ke FDF dengan Form Facade
Abstract: Ekspor data form yang terikat ke stream keluaran FDF.
---

Gunakan [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) untuk tugas ini. Contoh-contoh di bawah ini tetap mempertahankan kode C++ dan langkah-langkah Referensi API aslinya.

## Mengekspor FDF

Ekspor data form yang terikat ke stream keluaran FDF.

1. Buat [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Ikat input PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Tulis data FDF dengan [Form::ExportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/exportfdf/).
1. Gunakan aliran keluaran sebagai file data yang diekspor.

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
