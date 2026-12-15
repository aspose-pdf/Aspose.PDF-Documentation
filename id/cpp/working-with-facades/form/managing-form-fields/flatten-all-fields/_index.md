---
title: Meratakan Semua Field dalam C++
linktitle: Meratakan Semua Field
type: docs
weight: 10
url: /id/cpp/flatten-all-fields/
description: Meratakan Semua Field dalam C++ dengan Form facade di Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Meratakan Semua Field dengan Form Facade
Abstract: Meratakan semua field formulir ke dalam konten halaman sebelum menyimpan PDF.
---

Gunakan [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) untuk tugas ini. Contoh-contoh di bawah ini mempertahankan kode C++ asli dan langkah-langkah referensi API-nya.

## Meratakan semua bidang

Meratakan semua field formulir ke dalam konten halaman sebelum menyimpan PDF.

1. Buat [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Kaitkan masukan PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Meratakan bidang dengan [Form::FlattenAllFields()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/flattenallfields/).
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

void FlattenAllFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->FlattenAllFields();
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
