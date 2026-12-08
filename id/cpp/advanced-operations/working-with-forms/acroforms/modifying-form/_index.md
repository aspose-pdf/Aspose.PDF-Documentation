---
title: Memodifikasi medan formulir PDF dalam C++
linktitle: Memodifikasi AcroForm
type: docs
weight: 50
url: /id/cpp/modifying-form/
description: Membaca dan menetapkan batas medan teks, mengubah tampilan medan, menghapus medan bernama, serta mengosongkan teks dalam Objek-X Form yang dipilih menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Memperbarui Batas Medan, Font, dan Konten Formulir PDF dalam C++
Abstract: Pelajari cara mengubah pengaturan medan teks dan menghapus medan AcroForm bernama dengan Aspose.PDF for C++. Contoh terpisah mengosongkan teks di dalam Objek-X Form Tipepenyelarasan (Typewriter) yang cocok di halaman pertama.
---

Membaca dan menetapkan batas medan teks, mengubah tampilan medan, menghapus medan bernama, serta mengosongkan teks dalam Objek-X Form yang dipilih menggunakan Aspose.PDF for C++.

## Membaca batas teks field pertama

Formulir harus berisi setidaknya satu field. Hanya field pertama yang diperiksa; outputFile tidak digunakan.

1. Buka PDF input sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Pilih indeks 0 dari array Fields pada formulir.
1. Konversikan field ke [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/).
1. Cetak MaxLen jika konversi berhasil.

```cpp
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/TextBoxField.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Text;

void GetFieldLimit(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto field = document->get_Form()->get_Fields()->idx_get(0);
    if (auto textBoxField = System::ExplicitCast<TextBoxField>(field))
    {
        std::cout << (String::Format(u"Limit: {0}", textBoxField->get_MaxLen())) << std::endl;
    }
}
```

## Mengatur batas karakter bidang bernama

Input harus berisi bidang target. Cuplikan ini mempertahankan pemanggilan Save() kelas dasar terkualifikasi dari sumber.

1. Buat [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) dan ikatkan input PDF.
1. Panggil [SetFieldLimit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) untuk Nama Depan dengan batas 15.
1. Simpan melalui implementasi dasar SaveableFacade.

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>

using namespace System;

void SetFieldLimit(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::FormEditor>();
    form->BindPdf(inputFile);
    form->SetFieldLimit(String(u"First Name"), 15);
    form->Aspose::Pdf::Facades::SaveableFacade::Save(outputFile);
}
```

## Mengubah font bidang teks pertama

Formulir harus memiliki setidaknya satu bidang dan Calibri harus tersedia.

1. Buka input PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Pilih indeks bidang formulir 0 dan lakukan casting ke [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/).
1. Buat [DefaultAppearance](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/defaultappearance/) menggunakan Calibri dengan ukuran [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/), 10 dan teks berwarna hitam.
1. Tetapkan penampilan ketika casting berhasil.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DefaultAppearance.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/TextBoxField.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

void SetFormFieldFont(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto field = document->get_Form()->get_Fields()->idx_get(0);
    if (auto textBoxField = System::ExplicitCast<TextBoxField>(field))
    {
        textBoxField->set_DefaultAppearance(MakeObject<DefaultAppearance>(
            FontRepository::FindFont(String(u"Calibri")), 10, Color::get_Black()->ToRgb()));
    }

    document->Save(outputFile);
}
```

## Menghapus bidang AcroForm yang dinamai

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Panggil Delete() pada [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) untuk bidang bernama First Name.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;

void DeleteFormField(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Form()->Delete(String(u"First Name"));
    document->Save(outputFile);
}
```

## Hapus teks pada Objek XObjects Pengetik yang cocok

Ini memodifikasi Objek XForms terpilih, bukan nilai semua bidang AcroForm.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Enumerasi sumber daya [XForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/) pada halaman 1.
1. Pilih sumber daya yang IT-nya adalah Typewriter dan Subtipe-nya adalah Form.
1. Kunjungi setiap sumber daya yang dipilih menggunakan [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/).
1. Atur semua teks fragmen yang terdeteksi menjadi string kosong.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>

#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/FormType.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Text;

void ClearTextInForm(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& form : document->get_Pages()->idx_get(1)->get_Resources()->get_Forms())
    {
        if (String(u"Typewriter") == form->get_IT() && String(u"Form") == form->get_Subtype())
        {
            auto absorber = MakeObject<TextFragmentAbsorber>();
            absorber->Visit(form);

            for (auto& fragment : absorber->get_TextFragments())
            {
                fragment->set_Text(String::Empty);
            }
        }
    }
    document->Save(outputFile);
}
```
