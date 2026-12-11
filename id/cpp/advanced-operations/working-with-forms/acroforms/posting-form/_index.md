---
title: Tambahkan tindakan pengiriman formulir PDF dalam C++
linktitle: Mengirim Formulir
type: docs
weight: 60
url: /id/cpp/posting-form/
description: Tambahkan tombol kirim atau konfigurasikan SubmitFormAction eksplisit dalam sebuah PDF menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Konfigurasikan Tombol Kirim dan Target Pengiriman PDF dalam C++
Abstract: Pelajari cara menambahkan kontrol pengiriman formulir dengan Aspose.PDF for C++. Satu contoh menggunakan FormEditor, sedangkan contoh lain menempelkan SubmitFormAction pada bidang tombol.
---

Tambahkan tombol kirim atau konfigurasikan SubmitFormAction eksplisit dalam sebuah PDF menggunakan Aspose.PDF for C++.

## Menambahkan tombol submit dengan FormEditor

URL localhost adalah target pengiriman contoh. Membuat PDF tidak mengirimkan formulir; pengiriman bergantung pada aktivasi di penampil PDF yang mendukung dan tersedia endpoint-nya.

1. Buat [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) dengan jalur masukan dan jalur keluaran.
1. Panggil [AddSubmitBtn()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) dengan nama tombol, halaman 1, keterangan, URL target, dan persegi panjang.
1. Simpan PDF yang telah diedit.

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>

using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::FormEditor;
void AddSubmitButton(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>(inputFile, outputFile);
    editor->AddSubmitBtn(String(u"submitbutton"), 1, String(u"Submit"),
        String(u"http://localhost/testing/show"), 100, 450, 150, 475);
    editor->Save();
}
```

## Melampirkan aksi submit ke sebuah tombol

Contoh ini mempertahankan http://localhost:3000/submit sebagai endpoint sampel lokal. Sesuaikan dengan aplikasi penerima; cuplikan kode tidak memulai server atau melakukan pengiriman.

1. Buka PDF input sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [SubmitFormAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/submitformaction/) dan atur URL-nya melalui [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/).
1. Atur flag ExportFormat dan SubmitCoordinates.
1. Buat [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) pada halaman 1, atur nama dan kapan caption-nya, serta tetapkan event OnActivated.
1. Tambahkan tombol ke [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) pada halaman 1.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/RadioButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/SubmitFormAction.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>

#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Forms;


void AddSubmitAction(String inputFile, String outputFile)
{

    auto document = MakeObject<Document>(inputFile);
    auto submitAction = MakeObject<SubmitFormAction>();
    submitAction->set_Url(MakeObject<FileSpecification>(String(u"http://localhost:3000/submit")));
    submitAction->set_Flags(SubmitFormAction::ExportFormat | SubmitFormAction::SubmitCoordinates);

    auto submitButton = MakeObject<ButtonField>(
        document->get_Pages()->idx_get(1),
        MakeObject<Aspose::Pdf::Rectangle>(10, 10, 100, 40));
    submitButton->set_PartialName(String(u"SubmitButton"));
    submitButton->set_Value(String(u"Submit"));
    submitButton->set_OnActivated(submitAction);

    document->get_Form()->Add(submitButton, 1);
    document->Save(outputFile);
}
```
