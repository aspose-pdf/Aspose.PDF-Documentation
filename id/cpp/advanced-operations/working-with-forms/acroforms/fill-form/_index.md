---
title: Isi bidang formulir PDF dalam C++
linktitle: Isi AcroForm
type: docs
weight: 20
url: /id/cpp/fill-form/
description: Isi bidang bernama yang dipilih dalam formulir PDF yang ada menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Isi Bidang Bernama AcroForm dengan C++
Abstract: Pelajari cara mencocokkan nama bidang yang ada dan menetapkan nilai menggunakan Form facade dalam Aspose.PDF for C++. Contoh ini mengisi empat bidang yang dipilih dan menyimpan PDF yang telah diperbarui.
---

## Mengisi bidang bernama yang dipilih

Hanya nama bidang yang cocok yang diisi. Contoh ini tidak memeriksa hasil Boolean dari FillField().

1. Buat [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) facade untuk input PDF.
1. Siapkan nama dan nilai yang diberikan untuk Nama Depan, Nama Belakang, Kota, dan Negara.
1. Lakukan iterasi melalui FieldNames dan cocokkan empat nama target.
1. Panggil [FillField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) pada [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) untuk bidang yang cocok.
1. Simpan facade ke outputFile dan tutup file tersebut.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void FillForm(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    const String names[] = {u"First Name", u"Last Name", u"City", u"Country"};
    const String values[] = {u"Alexander_New", u"Greenfield_New", u"Yellowtown_New", u"Redland_New"};
    for (const auto &fieldName : form->get_FieldNames())
        for (int i = 0; i < 4; ++i)
            if (fieldName == names[i])
                form->FillField(fieldName, values[i]);
    form->Save(outputFile);
    form->Close();
}
```
