---
title: Buat Bidang Kotak Centang dalam C++
linktitle: Buat Bidang Kotak Centang
type: docs
weight: 10
url: /id/cpp/create-checkbox-field/
description: Buat Bidang Kotak Centang dalam C++ dengan fasad FormEditor di Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Buat Bidang Kotak Centang dengan Fasad FormEditor
Abstract: Tambahkan checkbox1 ke halaman 1 dengan nama, keterangan, dan kotak pembatasnya.
---

Gunakan [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) untuk tugas ini. Contoh-contoh di bawah ini tetap mempertahankan kode C++ dan langkah-langkah Referensi API aslinya.

## Membuat bidang kotak centang

Tambahkan checkbox1 ke halaman 1 dengan nama, keterangan, dan kotak pembatasnya.

1. Buat [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. Ikat input PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Buat bidang dengan [FormEditor::AddField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/addfield/).
1. Simpan PDF hasil dengan [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/).

```cpp
#include <Aspose.PDF.Cpp/Facades/FieldType.h>
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CreateCheckBoxField(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->AddField(FieldType::CheckBox, u"checkbox1", u"Check Box 1", 1, 240, 498, 256, 514);
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
