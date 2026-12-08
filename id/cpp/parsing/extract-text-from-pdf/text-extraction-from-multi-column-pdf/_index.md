---
title: Ekstrak teks dari PDF multi-kolom dalam C++
linktitle: Ekstraksi Teks dari PDF Multi-Kolom
type: docs
weight: 30
url: /id/cpp/text-extraction-from-multi-column-pdf/
description: Jelajahi pengurangan ukuran font dan pengaturan skala ekstraksi untuk teks dalam tata letak multi-kolom PDF dengan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Sesuaikan Ekstraksi Teks untuk Tata Letak Multi-Kolom PDF dalam C++
Abstract: Jelajahi pengurangan ukuran font dan pemformatan Pure dengan faktor skala untuk ekstraksi teks PDF dalam Aspose.PDF for C++. Contoh-contoh menunjukkan kedua pendekatan, tetapi urutan ekstraksi harus ditinjau untuk setiap dokumen input.
---

## Mengekstrak teks setelah mengurangi ukuran font

Sesuaikan ukuran fragmen teks dalam memori sebelum mengekstrak teks dari dokumen yang dimuat ulang.

Teknik ini mengubah dokumen antara. Tinjau urutan ekstraksi untuk masukan Anda; contoh ini tidak menjamin pengurutan kolom yang benar.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) dan proses semua halaman.
1. Kalikan ukuran font setiap fragmen dengan reduceRatio.
1. Simpan dokumen yang telah dimodifikasi ke aliran memori menggunakan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Muat ulang dokumen dari stream dan proses dengan [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/).
1. Tulis teks yang diekstraksi ke file keluaran.

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;


void ExtractTextReduceFont(String inputFile, String outputFile, float reduceRatio)
{
    auto document = MakeObject<Document>(inputFile);
    auto fragmentAbsorber = MakeObject<TextFragmentAbsorber>();
    document->get_Pages()->Accept(fragmentAbsorber);
    for (auto& fragment : fragmentAbsorber->get_TextFragments()) {
        fragment->get_TextState()
            ->set_FontSize((fragment->get_TextState()->get_FontSize() * reduceRatio));
    }

    auto stream = MakeObject<System::IO::MemoryStream>();
    document->Save(stream);
    auto document2 = MakeObject<Document>(stream);
    auto textAbsorber = MakeObject<TextAbsorber>();
    document2->get_Pages()->Accept(textAbsorber);
    System::IO::File::WriteAllText(outputFile, textAbsorber->get_Text());
}
```

## Mengekstrak teks dengan faktor skala

Konfigurasikan pemformatan teks murni dan faktor skala tanpa mengedit secara eksplisit fragmen teks.

1. Buka PDF input sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/) dan [TextExtractionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/) dengan pemformatan murni.
1. Set ScaleFactor ke reduceRatio dan tetapkan opsi ekstraksi.
1. Proses semua halaman.
1. Tulis teks yang diekstraksi ke file keluaran.

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextExtractionOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;


void ExtractTextScaleFactor(String inputFile, String outputFile, float reduceRatio)
{
    auto document = MakeObject<Document>(inputFile);
    auto textAbsorber = MakeObject<TextAbsorber>();
    auto extractionOptions = MakeObject<TextExtractionOptions>(TextExtractionOptions::TextFormattingMode::Pure);
    extractionOptions->set_ScaleFactor(reduceRatio);
    textAbsorber->set_ExtractionOptions(extractionOptions);
    document->get_Pages()->Accept(textAbsorber);
    System::IO::File::WriteAllText(outputFile, textAbsorber->get_Text());
}
```
