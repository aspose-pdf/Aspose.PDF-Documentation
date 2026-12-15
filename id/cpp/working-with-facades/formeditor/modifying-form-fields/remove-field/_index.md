---
title: Hapus Field dalam C++
linktitle: Hapus Field
type: docs
weight: 60
url: /id/cpp/remove-field/
description: Hapus Field dalam C++ dengan facade FormEditor di Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Hapus Field dengan Facade FormEditor
Abstract: Hapus field Negara dari PDF.
---

Gunakan [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) untuk tugas ini. Contoh-contoh di bawah ini mempertahankan kode C++ dan langkah-langkah Referensi API asli.

## Menghapus field

Hapus field Negara dari PDF.

1. Buat [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. Ikat input PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Hapus field dengan [FormEditor::RemoveField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/removefield/).
1. Simpan PDF hasil dengan [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/).

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void RemoveField(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->RemoveField(u"Country");
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
