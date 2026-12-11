---
title: Salin Field Internal di C++
linktitle: Salin Field Internal
type: docs
weight: 20
url: /id/cpp/copy-inner-field/
description: Salin Field Internal di C++ dengan fassade FormEditor di Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Salin Field Internal dengan Fassade FormEditor
Abstract: Salin Nama Depan ke Nama Depan Salin di halaman 2 pada koordinat yang ditentukan.
---

Gunakan [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) untuk tugas ini. Contoh-contoh di bawah ini mempertahankan kode C++ dan langkah-langkah Referensi API asli.

## Menyalin bidang dalam

Salin Nama Depan ke Nama Depan Salin di halaman 2 pada koordinat yang ditentukan.

1. Buat [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. Kaitkan input PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Salin bidang di dalam dokumen dengan [FormEditor::CopyInnerField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/copyinnerfield/).
1. Simpan PDF hasil dengan [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/).

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CopyInnerField(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->CopyInnerField(u"First Name", u"First Name Copy", 2, 200, 600);
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
