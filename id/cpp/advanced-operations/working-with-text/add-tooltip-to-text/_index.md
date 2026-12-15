---
title: Tambahkan Tooltip ke Teks PDF dalam C++
linktitle: Tooltip PDF
type: docs
weight: 20
url: /id/cpp/pdf-tooltip/
description: Tambahkan tooltip ke teks PDF yang dicari dan tampilkan bidang teks tersembunyi saat di-hover menggunakan bidang formulir dan tindakan C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Buat tooltip teks PDF dan bidang hover dalam C++
Abstract: Gunakan hasil pencarian teks untuk memosisikan bidang formulir interaktif di atas teks PDF. Contoh-contoh ini mengatur tooltip tombol dan melampirkan tindakan tampilkan dan sembunyikan ke bidang teks baca-saja.
---

Buat tooltip teks PDF dengan bidang formulir yang diposisikan di atas teks yang cocok. Contoh-contoh ini menghasilkan PDF satu halaman, menyimpan dan membukanya kembali untuk memperoleh batas teks, lalu menambahkan bidang interaktif. Perilaku tooltip dan hover bergantung pada penampil PDF yang mendukung bidang formulir dan tindakan.

## Sebelum Anda memulai

Konfigurasikan proyek C++ dengan Aspose.PDF for C++ dan terapkan lisensi Anda jika tersedia. Cuplikan kode berikut merupakan fungsi-fungsi independen yang diadaptasi dari contoh-contoh yang disediakan: kualifikasi header dan namespace proyek contoh telah dihapus, sementara operasi-operasi PDF tetap dipertahankan. Sertakan header yang ditampilkan bersama setiap fungsi serta panggil fungsinya dari aplikasi Anda. Fungsi-fungsi pembantu, bila diperlukan, disertakan dalam blok yang sama.

Tentukan jalur PDF tujuan sebagai `outputFile`. Sebagian besar fungsi membuat teks sendiri dan tidak memanfaatkan `inputFile`; pengecualian berupa fungsi yang membaca teks, gambar, atau font dijelaskan di bawah ini. Pastikan font yang disebutkan dalam setiap contoh tersedia.

API utama yang digunakan di sini adalah [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/), [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/), [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/), [HideAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/hideaction/).

## Tooltip teks

### Menambahkan tooltip pada teks yang telah dicari

Cari teks yang dihasilkan pada semua halaman dan buat objek ButtonField di atas persegi panjang yang cocok. Atur AlternateName ke teks tooltip pendek atau panjang, lalu tambahkan field-field tersebut ke halaman 1, yang merupakan satu-satunya halaman yang dibuat oleh contoh ini.

1. Buat dan simpan sebuah PDF satu halaman yang berisi frasa-frasa yang akan dicari.
1. Buka kembali PDF dan gunakan [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) untuk mencari kedua frasa di seluruh dokumen.
1. Buat sebuah [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) di atas setiap kecocokan, atur `AlternateName`-nya ke teks tooltip, dan tambahkan field-field tersebut ke halaman 1.
1. Simpan PDF ke `outputFile` dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Forms;

void AddToolTipToSearchedText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add()->get_Paragraphs()->Add(
        MakeObject<TextFragment>(String(u"Move the mouse cursor here to display a tooltip")));
    document->get_Pages()->idx_get(1)->get_Paragraphs()->Add(
        MakeObject<TextFragment>(String(u"Move the mouse cursor here to display a very long tooltip")));
    document->Save(outputFile);
    document->Dispose();

    document = MakeObject<Document>(outputFile);
    auto absorber =
        MakeObject<TextFragmentAbsorber>(String(u"Move the mouse cursor here to display a tooltip"));
    document->get_Pages()->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        auto field = MakeObject<ButtonField>(fragment->get_Page(), fragment->get_Rectangle());
        field->set_AlternateName(String(u"Tooltip for text."));
        document->get_Form()->Add(field, 1);
    }

    absorber = MakeObject<TextFragmentAbsorber>(
        String(u"Move the mouse cursor here to display a very long tooltip"));
    document->get_Pages()->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        auto field = MakeObject<ButtonField>(fragment->get_Page(), fragment->get_Rectangle());
        field->set_AlternateName(String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit,") +
                                 String(u" sed do eiusmod tempor incididunt ut labore et dolore magna") +
                                 String(u" aliqua. Ut enim ad minim veniam, quis nostrud exercitation") +
                                 String(u" ullamco laboris nisi ut aliquip ex ea commodo consequat.") +
                                 String(u" Duis aute irure dolor in reprehenderit in voluptate velit") +
                                 String(u" esse cillum dolore eu fugiat nulla pariatur. Excepteur sint") +
                                 String(u" occaecat cupidatat non proident, sunt in culpa qui officia") +
                                 String(u" deserunt mollit anim id est laborum."));
        document->get_Form()->Add(field, 1);
    }

    document->Save(outputFile);
    document->Dispose();
}
```

### Tampilkan blok teks tersembunyi saat kursor diarahkan (hover)

Cari frasa yang dihasilkan dan gunakan kecocokan pertamanya sebagai persegi panjang pemicu. Tambahkan TextBoxField yang tersembunyi dan hanya-baca pada halaman 1 di (100, 700, 220, 740), lalu lampirkan objek HideAction ke event OnEnter dan OnExit tombol untuk menampilkan dan menyembunyikan field tersebut.

1. Buat dan simpan sebuah PDF satu halaman yang berisi frasa pemicu.
1. Buka kembali PDF, cari frasa tersebut dengan [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/),, dan gunakan kecocokan pertama sebagai persegi panjang pemicu.
1. Tambahkan [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/) yang tersembunyi dan hanya-baca ke halaman 1, lalu letakkan [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) di atas kecocokan tersebut.
1. Lampirkan objek [HideAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/hideaction/) ke event `OnEnter` dan `OnExit` tombol untuk menampilkan dan menyembunyikan kotak teks.
1. Simpan PDF ke `outputFile` dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Border.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Characteristics.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DefaultAppearance.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/TextBoxField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/HideAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <drawing/color.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Annotations;
using Aspose::Pdf::Color;

void CreateHiddenTextBlock(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add()->get_Paragraphs()->Add(
        MakeObject<TextFragment>(String(u"Move the mouse cursor here to display floating text")));
    document->Save(outputFile);

    document->Dispose();

    document = MakeObject<Document>(outputFile);
    auto absorber =
        MakeObject<TextFragmentAbsorber>(String(u"Move the mouse cursor here to display floating text"));
    document->get_Pages()->Accept(absorber);
    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);

    auto floatingField = MakeObject<TextBoxField>(
        fragment->get_Page(), MakeObject<Aspose::Pdf::Rectangle>(100.0, 700.0, 220.0, 740.0, false));
    floatingField->set_Value(String(u"This is the \"floating text field\"."));
    floatingField->set_ReadOnly(true);
    floatingField->set_Flags(floatingField->get_Flags() | AnnotationFlags::Hidden);
    floatingField->set_PartialName(String(u"FloatingField_1"));
    floatingField->set_DefaultAppearance(
        MakeObject<DefaultAppearance>(String(u"Helv"), 10, System::Drawing::Color::get_Blue()));
    floatingField->get_Characteristics()->set_Background(System::Drawing::Color::get_Cyan());
    floatingField->get_Characteristics()->set_Border(System::Drawing::Color::get_Blue());
    floatingField->set_Border(MakeObject<Border>(floatingField));
    floatingField->get_Border()->set_Width(1);
    floatingField->set_Multiline(true);

    document->get_Form()->Add(floatingField, 1);

    auto buttonField = MakeObject<ButtonField>(fragment->get_Page(), fragment->get_Rectangle());
    buttonField->get_Actions()->set_OnEnter(MakeObject<HideAction>(floatingField, false));
    buttonField->get_Actions()->set_OnExit(MakeObject<HideAction>(floatingField));

    document->get_Form()->Add(buttonField, 1);
    document->Save(outputFile);
    document->Dispose();
}
```

## Topik teks terkait

- [Bekerja dengan teks](/pdf/id/cpp/working-with-text/)
- [Menambahkan Teks ke PDF di C++](/pdf/id/cpp/add-text-to-pdf-file/)
- [Gunakan FloatingBox untuk Tata Letak PDF di C++](/pdf/id/cpp/floating-box/)
- [Ganti Teks dalam PDF dengan C++](/pdf/id/cpp/replace-text-in-pdf/)
- [Putar Teks PDF dalam C++](/pdf/id/cpp/rotate-text-inside-pdf/)
- [Cari dan Ekstrak Teks PDF dalam C++](/pdf/id/cpp/search-and-get-text-from-pdf/)
- [Format Teks PDF dalam C++](/pdf/id/cpp/text-formatting-inside-pdf/)

Untuk tipe dan anggota tambahan, lihat [Aspose.PDF for C++ API reference](https://reference.aspose.com/pdf/cpp/).
