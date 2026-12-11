---
title: Impor dan ekspor data form PDF dalam C++
linktitle: Impor dan Ekspor Data Form
type: docs
weight: 40
url: /id/cpp/import-export-form-data/
description: Ekspor dan impor data form PDF dalam format FDF, XFDF, dan XML menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Tukar Data AcroForm melalui FDF, XFDF, dan XML dalam C++
Abstract: Pelajari cara memindahkan data field antara PDF dan file data eksternal menggunakan Aspose.PDF for C++. Contoh-contoh ini mengekspor tiga format dan mengimpor file data yang sesuai sebelum menyimpan PDF yang telah diperbarui.
---

## Mengekspor data formulir ke FDF

1. Buat sebuah facade [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) untuk input PDF.
1. Buat aliran keluaran yang dapat ditulis.
1. Panggil [ExportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) pada [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) bersama dengan stream.
1. Tutup stream dan fasadanya.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>

using namespace System;

void ExportDataToFdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::Create(outputFile);
    form->ExportFdf(stream);
    stream->Close();
    form->Close();
}
```

## Mengekspor data formulir ke XFDF

1. Buat facade [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) untuk input PDF.
1. Buat aliran keluaran yang dapat ditulis.
1. Panggil [ExportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) pada [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) dengan stream.
1. Tutup stream dan fasadanya.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExportDataToXfdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::Create(outputFile);
    form->ExportXfdf(stream);
    stream->Close();
    form->Close();
}
```

## Mengekspor data formulir ke XML

1. Buat sebuah facade [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) untuk input PDF.
1. Buat aliran keluaran yang dapat ditulis.
1. Panggil [ExportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) pada [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) dengan stream.
1. Tutup stream dan fasadanya.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExportDataToXml(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::Create(outputFile);
    form->ExportXml(stream);
    stream->Close();
    form->Close();
}
```

## Mengimpor data formulir dari FDF

File data diselesaikan relatif terhadap outputFile, bukan inputFile.

1. Buat sebuah [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) facade untuk PDF input.
1. Buka StudentInfoFormElectronic.fdf dari direktori output PDF.
1. Panggil [ImportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) pada [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) dengan stream.
1. Simpan PDF yang telah dimodifikasi ke outputFile.
1. Tutup aliran masukan dan fasadanya.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ImportDataFromFdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::OpenRead(System::IO::Path::Combine(
        System::IO::Path::GetDirectoryName(outputFile), u"StudentInfoFormElectronic.fdf"));
    form->ImportFdf(stream);
    form->Save(outputFile);
    stream->Close();
    form->Close();
}
```

## Mengimpor data formulir dari XFDF

File data diselesaikan relatif terhadap outputFile, bukan inputFile.

1. Buat fasad [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) untuk PDF masukan.
1. Buka StudentInfoFormElectronic.xfdf dari direktori keluaran PDF.
1. Panggil [ImportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) pada [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) dengan stream.
1. Simpan PDF yang telah dimodifikasi ke outputFile.
1. Tutup aliran masukan dan fasadanya.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ImportDataFromXfdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::OpenRead(System::IO::Path::Combine(
        System::IO::Path::GetDirectoryName(outputFile), u"StudentInfoFormElectronic.xfdf"));
    form->ImportXfdf(stream);
    form->Save(outputFile);
    stream->Close();
    form->Close();
}
```

## Mengimpor data form dari XML

Contoh XML menutup stream dan facade setelah berhasil dan saat System::Exception ditangkap, lalu melemparkan kembali exception tersebut.

1. Buat facade [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) untuk input PDF.
1. Buka StudentInfoFormElectronic.xml dari direktori output PDF.
1. Panggil [ImportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) pada [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) dengan aliran data.
1. Simpan PDF yang telah dimodifikasi ke outputFile.
1. Tutup aliran masukan dan fasadanya.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ImportDataFromXml(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::OpenRead(System::IO::Path::Combine(
        System::IO::Path::GetDirectoryName(outputFile), u"StudentInfoFormElectronic.xml"));

    const auto cleanup = [&]() {
        stream->Close();
        form->Close();
    };

    try {
        form->ImportXml(stream);
        form->Save(outputFile);
    }
    catch (const System::Exception&) {
        cleanup();
        throw;
    }

    cleanup();
}
```
