---
title: Isi Bidang Kotak Centang di C++
linktitle: Isi Bidang Kotak Centang
type: docs
weight: 20
url: /id/cpp/fill-check-box-fields/
description: Isi Bidang Kotak Centang di C++ menggunakan Form facade di Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Isi Bidang Kotak Centang dengan Form Facade
Abstract: Atur subscribe_newsletter dan accept_terms ke nilai ekspor Yes.
---

Gunakan [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) untuk tugas ini. Contoh-contoh di bawah ini mempertahankan kode C++ dan langkah-langkah Referensi API asli.

## Mengisi kolom kotak cek

Atur subscribe_newsletter dan accept_terms ke nilai ekspor Yes.

1. Buat [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Kaitkan input PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Isi kolom bernama dengan [Form::FillField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/fillfield/).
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

void FillCheckBoxFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->FillField(u"subscribe_newsletter", String(u"Yes"));
    form->FillField(u"accept_terms", String(u"Yes"));
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
