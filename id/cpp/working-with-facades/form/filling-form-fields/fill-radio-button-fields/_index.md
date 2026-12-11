---
title: Isi Field Tombol Radio di C++
linktitle: Isi Field Tombol Radio
type: docs
weight: 30
url: /id/cpp/fill-radio-button-fields/
description: Isi Field Tombol Radio di C++ dengan Form facade di Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Isi Field Tombol Radio dengan Form Facade
Abstract: Pilih indeks opsi 0 pada field jenis kelamin.
---

Gunakan [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) untuk tugas ini. Contoh-contoh di bawah ini mempertahankan kode C++ dan langkah-langkah Referensi API asli.

## Mengisi kolom tombol radio

Pilih indeks opsi 0 pada field jenis kelamin.

1. Buat [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Kaitkan input PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Isi kolom yang dinamai dengan [Form::FillField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/fillfield/).
1. Simpan PDF hasil dengan [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Form
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Form = Aspose::Pdf::Facades::Form;

void FillRadioButtonFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->FillField(u"gender", 0);
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
