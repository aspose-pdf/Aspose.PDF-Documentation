---
title: Ekstrak data formulir PDF dalam C++
linktitle: Ekstrak AcroForm
type: docs
weight: 30
url: /id/cpp/extract-form/
description: Baca nilai bidang formulir PDF dan ekspor objek JSON nama-ke-nilai menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Baca Nilai AcroForm dan Ekspor Data Bidang ke JSON dalam C++
Abstract: Pelajari cara mendaftar nama bidang dan mengambil nilai melalui fasad Form di Aspose.PDF for C++. Contoh JSON melakukan escape string, sementara titik masuk kedua menyerahkan implementasi tersebut ke implementasi yang sama.
---

Baca nilai bidang formulir PDF dan ekspor objek JSON nama-ke-nilai menggunakan Aspose.PDF for C++.

## Mencetak nama dan nilai field

Parameter outputFile tidak digunakan; hasil dicetak ke konsol.

1. Buat facade [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) untuk input PDF.
1. Iterasi melalui FieldNames.
1. Panggil [GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) pada [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) untuk setiap nama dan cetak nilainya.
1. Cetak jumlah field dan tutup facade.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void GetValuesFromAllFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    for (const auto &name : form->get_FieldNames())
        std::cout << name << ": " << form->GetField(name) << std::endl;

    std::cout << "Fields: " << form->get_FieldNames()->get_Length() << std::endl;
    form->Close();
}
```

## Mengekspor nilai field sebagai JSON

Ini mengekspor nama dan nilai, bukan definisi field lengkap, geometri widget, atau pengaturan tampilan.

1. Buat [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) facade untuk input PDF.
1. Tentukan helper yang melakukan escape pada tanda petik, backslash, dan karakter kontrol.
1. Iterasi melalui FieldNames dan ambil setiap nilainya menggunakan [GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) pada [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Bangun objek JSON yang propertinya memetakan nama field ke nilai string.
1. Tulis teks JSON ke outputFile dan tutup fasad.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFormFieldsToJson(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto escape = [](const String &value) {
        String result;
        for (int i = 0; i < value.get_Length(); ++i)
        {
            char16_t c = value[i];
            if (c == u'"' || c == u'\\')
            {
                result += u'\\';
                result += c;
            }
            else if (c < 0x20)
                result += String::Format(u"\\u{0:x4}", static_cast<int>(c));
            else
                result += c;
        }
        return result;
    };
    String json = u"{\n";
    auto names = form->get_FieldNames();
    for (int i = 0; i < names->get_Length(); ++i)
    {
        auto name = names->idx_get(i);
        json += u"    \"" + escape(name) + u"\": \"" + escape(form->GetField(name)) + u"\"";
        if (i + 1 < names->get_Length())
            json += u",";
        json += u"\n";
    }
    json += u"}\n";
    System::IO::File::WriteAllText(outputFile, json);
    form->Close();
}
```

## Menggunakan titik masuk JSON delegasi

Meskipun ada sufiks Doc, pembungkus ini tidak menggunakan API serialisasi JSON berbasis Dokumen yang terpisah.

1. Jagalah deklarasi dan implementasi dari ExtractFormFieldsToJson() tetap tersedia.
1. Panggil ExtractFormFieldsToJsonDoc() dengan jalur input PDF dan output JSON.
1. Biarkan ia mendelegasikan ke pengekspor JSON sebelumnya.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFormFieldsToJsonDoc(String inputFile, String outputFile)
{
    ExtractFormFieldsToJson(inputFile, outputFile);
}
```
