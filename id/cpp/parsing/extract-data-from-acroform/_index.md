---
title: Ekstrak data AcroForm di C++
linktitle: Ekstrak Data dari AcroForm
type: docs
weight: 50
url: /id/cpp/extract-data-from-acroform/
description: Baca field formulir PDF dan ekspor nilai ke XML, FDF, XFDF, atau file bergaya JSON menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Baca dan Ekspor Nilai Field Formulir PDF di C++
Abstract: Pelajari cara membaca nama dan nilai field AcroForm dengan Aspose.PDF for C++. Contoh-contoh tersebut mengekspor data formulir ke XML, FDF, dan XFDF, serta menulis nilai field ke file bergaya JSON.
---

Baca field formulir PDF dan ekspor nilai ke XML, FDF, XFDF, atau file bergaya JSON menggunakan Aspose.PDF for C++.

## Membaca nama bidang dan nilainya

Cetak nama dan nilai sebagian dari setiap bidang formulir.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Dapatkan bidang formulir dokumen.
1. Iterasi melalui bidang-bidang tersebut dan baca PartialName serta Value.
1. Cetak setiap nama dan nilainya.

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFormFields(System::String inputFile)
{
    // Open document
    auto document = MakeObject<Document>(inputFile);

    // Get values from all fields
    for (auto& formField : document->get_Form()->get_Fields()) {
        System::Console::WriteLine(u"Field Name : {0}", formField->get_PartialName());
        System::Console::WriteLine(u"Value : {0}", formField->get_Value());
    }
}
```

## Mengekspor data formulir ke XML

Tuliskan data formulir ke aliran keluaran XML.

1. Buat fachada [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) dari berkas masukan.
1. Buka aliran keluaran yang dapat ditulis.
1. Panggil [ExportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) dengan aliran tersebut.
1. Tutup aliran keluaran.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Facades/Form.h>

void ExtractFormFieldsToXML(System::String inputFile, System::String outputFile)
{

    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto fdfOutputStream = System::IO::File::OpenWrite(outputFile);

    // Export data
    form->ExportXml(fdfOutputStream);

    // Close file stream
    fdfOutputStream->Close();
}
```

## Mengekspor data formulir ke FDF

Tulis data formulir ke aliran keluaran FDF.

1. Buat fasad [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) dari file input.
1. Buka aliran keluaran yang dapat ditulis.
1. Panggil [ExportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) dengan aliran tersebut.
1. Tutup aliran keluaran.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Facades/Form.h>

void ExtractFormExportFDF(System::String inputFile, System::String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);

    auto fdfOutputStream = System::IO::File::OpenWrite(outputFile);

    // Export data
    form->ExportFdf(fdfOutputStream);

    // Close file stream
    fdfOutputStream->Close();
}
```

## Mengekspor data formulir ke XFDF

Tulis data formulir ke aliran keluaran XFDF.

1. Buat [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) facade dari file input.
1. Buka aliran keluaran yang dapat ditulis.
1. Panggil [ExportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) dengan stream.
1. Tutup aliran keluaran.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Facades/Form.h>

void ExtractFormExportXFDF(System::String inputFile, System::String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);

    auto fdfOutputStream = System::IO::File::OpenWrite(outputFile);

    // Export data
    form->ExportXfdf(fdfOutputStream);

    // Close file stream
    fdfOutputStream->Close();
}
```

## Mengekspor nilai field ke file bergaya JSON

Buat pemetaan objek yang memetakan nama field ke nilai dan tulis di sebelah PDF input.

Helper hanya meng-escape backslash dan tanda kutip. Nilai-nilai yang mengandung karakter kontrol seperti baris baru memerlukan escaping JSON tambahan. Contoh ini menimpa jalur output JSON yang diturunkan.

1. Buat [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) facade dari file input.
1. Baca FieldNames dan ambil setiap nilai dengan [GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Lakukan escaping pada backslash dan tanda petik menggunakan helper yang diberikan.
1. Bangun teks objek menggunakan StringBuilder.
1. Simpan teks ke inputFile .json.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/Form.h>

using namespace System;
using namespace Aspose::Pdf::Facades;

static String escapeJson(String value) {
    if (value == nullptr) {
        return String::Empty;
    }
    return value
        .Replace(u"\\", u"\\\\")
        .Replace(u"\"", u"\\\"");
}

void ExtractFormFieldsToJSON(System::String inputFile)
{
    auto form = MakeObject<Form>(inputFile);

    auto json = MakeObject<System::Text::StringBuilder>();
    json->Append(u"{\n");
    auto fieldNames = form->get_FieldNames();
    for (int i = 0; i < fieldNames->get_Length(); i++) {
        String fieldName = fieldNames[i];
        json->Append(u"    \"")
            ->Append(escapeJson(fieldName))
            ->Append(u"\": \"")
            ->Append(escapeJson(form->GetField(fieldName)))
            ->Append(u"\"");
        if (i < fieldNames->get_Length() - 1) {
            json->Append(u",");
        }
        json->Append(u"\n");
    }
    json->Append(u"}\n");
    System::IO::File::WriteAllText(inputFile + u".json", json->ToString());
}
```
