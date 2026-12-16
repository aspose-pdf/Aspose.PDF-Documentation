---
title: Atur URL Kirim di C++
linktitle: Atur URL Kirim
type: docs
weight: 40
url: /id/cpp/set-submit-url/
description: Atur URL Kirim di C++ dengan fassade FormEditor di Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Atur URL Kirim dengan Fassade FormEditor
Abstract: Konfigurasikan Script_Demo_Button untuk mengirim XFDF ke endpoint HTTPS contoh.
---

Gunakan [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) untuk tugas ini. Contoh-contoh di bawah ini mempertahankan kode C++ dan langkah-langkah Referensi API asli.

## Mengatur URL pengiriman

Konfigurasikan Script_Demo_Button untuk mengirim XFDF ke endpoint HTTPS contoh.

1. Buat [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. Kaitkan masukan PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Atur titik akhir pengiriman dengan [FormEditor::SetSubmitUrl()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/setsubmiturl/).
1. Atur format pengiriman dengan [FormEditor::SetSubmitFlag()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/setsubmitflag/).
1. Simpan PDF yang dihasilkan dengan [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/).

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <Aspose.PDF.Cpp/Facades/SubmitFormFlag.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SetSubmitUrl(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->SetSubmitUrl(u"Script_Demo_Button", u"https://www.example.com/submit");
    editor->SetSubmitFlag(u"Script_Demo_Button", SubmitFormFlag::Xfdf);
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
