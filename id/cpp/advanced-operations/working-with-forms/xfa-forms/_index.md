---
title: Konversi formulir XFA ke AcroForms dalam C++
linktitle: Formulir XFA
type: docs
weight: 80
url: /id/cpp/xfa-forms/
description: Konversi formulir XFA ke AcroForm standar dan opsional mengabaikan flag NeedsRendering menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ubah Tipe Formulir XFA menjadi AcroForm Standar dalam C++
Abstract: Pelajari cara mengatur tipe formulir PDF menjadi Standar dengan Aspose.PDF for C++. Contoh kedua memeriksa flag rendering XFA sebelum mengaktifkan IgnoreNeedsRendering dan menyimpan dokumen yang telah dikonversi.
---

## Mengonversi formulir XFA dinamis

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Dapatkan [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) dan atur Tipenya menjadi [FormType](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/formtype/)::Standard.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/FormType.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;

void ConvertDynamicXfaToAcroform(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Form()->set_Type(FormType::Standard);
    document->Save(outputFile);
}
```

## Mengonversi dengan pemeriksaan flag rendering XFA

Tinjau field dan tampilan yang dikonversi untuk masukan Anda, terutama ketika mengabaikan persyaratan rendering.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Dapatkan [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) dan periksa apakah nilainya tidak null.
1. Ketika HasXfa dan NeedsRendering bernilai true, atur IgnoreNeedsRendering menjadi true.
1. Atur Type menjadi [FormType](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/formtype/)::Standard.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/FormType.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

void ConvertXfaFormWithIgnoreNeedsRendering(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto form = document->get_Form();

    if (form != nullptr)
    {
        if (form->get_HasXfa() && form->get_NeedsRendering())
        {
            form->set_IgnoreNeedsRendering(true);
        }
        form->set_Type(FormType::Standard);
    }

    document->Save(outputFile);
}
```
