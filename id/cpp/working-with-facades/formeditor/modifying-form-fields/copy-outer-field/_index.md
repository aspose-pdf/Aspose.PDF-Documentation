---
title: Salin Field Luar di C++
linktitle: Salin Field Luar
type: docs
weight: 30
url: /id/cpp/copy-outer-field/
description: Salin Field Luar di C++ dengan facade FormEditor di Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Salin Field Luar dengan Facade FormEditor
Abstract: Buat PDF tujuan baru berbasis satu halaman dan salin First Name dari PDF sumber ke dalamnya.
---

Gunakan [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) untuk tugas ini. Contoh-contoh di bawah ini tetap mempertahankan kode C++ dan langkah-langkah Referensi API aslinya.

## Menyalin bidang luar

Buat PDF tujuan baru berbasis satu halaman dan salin First Name dari PDF sumber ke dalamnya.

1. Buat [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. Buat atau buka [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan siapkan halaman-halamannya seperti yang ditunjukkan.
1. Ikat masukan PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Salin bidang dari PDF lain menggunakan [FormEditor::CopyOuterField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/copyouterfield/).
1. Simpan PDF hasil dengan [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CopyOuterField(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();

    document->get_Pages()->Add();
    document->Save(outputFile);

    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(outputFile);
    editor->CopyOuterField(inputFile, u"First Name", 1, 200, 600);
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
