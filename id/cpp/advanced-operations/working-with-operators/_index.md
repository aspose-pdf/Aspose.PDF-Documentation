---
title: Bekerja dengan operator PDF dalam C++
linktitle: Bekerja dengan Operator
type: docs
weight: 80
url: /id/cpp/operators/
description: Gunakan operator PDF untuk menambahkan gambar, menghapus instruksi grafis terpilih, dan menggambar XForms yang dapat digunakan kembali dengan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Kendalikan Stream Konten PDF dan Gunakan Kembali XForms dalam C++
Abstract: Pelajari cara memanipulasi stream konten halaman menggunakan Aspose.PDF for C++. Contoh-contoh tersebut menempatkan gambar dengan operator keadaan grafis dan transformasi, menghapus operator penggambaran jalur terpilih, serta menggambar gambar dua kali melalui XForms yang dapat digunakan kembali.
---

Operator PDF adalah instruksi dalam sebuah stream konten yang mengendalikan bagaimana teks, gambar, dan grafik vektor digambar. Aspose.PDF for C++ mengungkapkan instruksi-instruksi ini melalui koleksi Contents halaman dan kelas-kelas di namespace Aspose::Pdf::Operators.

Gunakan operator ketika Anda memerlukan kontrol langsung atas instruksi gambar dan transformasi. Contoh-contoh berikut memodifikasi halaman pertama dari PDF yang sudah ada. Setiap fungsi menerima jalur PDF masukan dan jalur PDF keluaran.

## Menambahkan gambar menggunakan operator PDF

Contoh ini memuat PDFOperators.jpg dari direktori yang sama dengan PDF masukan dan menambahkannya ke sumber daya halaman pertama. Kemudian, operator ditambahkan untuk melukis gambar tersebut.

GSave mempertahankan keadaan grafis saat ini, ConcatenateMatrix menskalakan dan memosisikan gambar, Do melukis sumber daya gambar bernama, dan GRestore mengembalikan keadaan sebelumnya. Matriks menentukan penempatan sebesar 100 x 100 yang ditranslasikan ke posisi (100, 100) dalam sistem koordinat saat ini.

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buka PDFOperators.jpg sebagai aliran berkas.
1. Dapatkan halaman pertama dan tambahkan gambar ke koleksi [Resources.Images](https://reference.aspose.com/pdf/cpp/aspose.pdf/resources/get_images/)-nya.
1. Lampirkan [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) untuk melestarikan keadaan grafis.
1. Tambahkan [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/) untuk menetapkan skala dan posisi gambar.
1. Lampirkan [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) dengan nama sumber daya gambar yang dikembalikan.
1. Tambahkan [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) untuk mengembalikan keadaan grafis.
1. Simpan PDF output dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) dan tutup aliran gambar.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <system/collections/list.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void AddImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto image = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"PDFOperators.jpg"));
    auto page = document->get_Pages()->idx_get(1);
    auto name = page->get_Resources()->get_Images()->Add(image);
    page->get_Contents()->Add(MakeObject<GSave>());
    page->get_Contents()->Add(MakeObject<ConcatenateMatrix>(100, 0, 0, 100, 100, 100));
    page->get_Contents()->Add(MakeObject<Do>(name));
    page->get_Contents()->Add(MakeObject<GRestore>());
    document->Save(outputFile);
    image->Close();
}
```

## Menghapus operator grafik yang dipilih

Contoh ini mengumpulkan operator Stroke, ClosePathStroke, dan Fill dari aliran konten halaman pertama dan menghapusnya setelah enumeration. Pengumpulan operator terlebih dahulu menghindari modifikasi koleksi selama iterasi melalui koleksi tersebut.

Contoh ini hanya menghapus jenis operator berikut dari aliran konten halaman. Tidak menghapus sumber daya gambar, menyunting secara rekursif XForms, atau mencakup setiap operator penggambaran jalur. Tinjau hasilnya terhadap dokumen sumber karena instruksi lain dalam aliran tetap ada.

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Dapatkan koleksi [Contents](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_contents/) halaman pertama.
1. Buat daftar untuk menampung objek [Operator](https://reference.aspose.com/pdf/cpp/aspose.pdf/operator/) yang akan dihapus.
1. Iterasi melalui stream konten dan kumpulkan operator [Stroke](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/stroke/),, [ClosePathStroke](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/closepathstroke/),, dan [Fill](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/fill/).
1. Panggil [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/delete/) untuk menghapus operator yang telah dikumpulkan dari [Contents](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_contents/).
1. Simpan PDF yang telah diperbarui menggunakan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <system/collections/list.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void RemoveGraphics(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto contents = document->get_Pages()->idx_get(1)->get_Contents();
    auto removed = MakeObject<System::Collections::Generic::List<SharedPtr<Operator>>>();
    for (auto& item : contents)
    {
        if (System::ExplicitCast<Stroke>(item)
            || System::ExplicitCast<ClosePathStroke>(item)
            || System::ExplicitCast<Fill>(item))
            removed->Add(item);
    }
    contents->Delete(removed);
    document->Save(outputFile);
}
```

## Menggambar XForm yang dapat digunakan kembali pada sebuah halaman

XForm adalah objek bentuk XObject yang stream kontennya dapat digambar lebih dari sekali. Contoh ini membuat XForm yang berisi sample-cover.jpg dan menggambarnya dua kali pada halaman pertama.

File citra harus berada di direktori yang sama dengan PDF masukan. Suatu matriks di dalam bentuk menskalakan citra menjadi 200x200 unit. Operator halaman kemudian menerjemahkan bentuk tersebut ke posisi (100, 500) dan (100, 300), memanfaatkan kembali sumber daya bentuk yang sama.

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan arus gambar sample-cover.jpg.
1. Dapatkan halaman pertama dan kumpulan [Contents](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_contents/)-nya.
1. Sisipkan [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) sebelum konten halaman yang sudah ada dan tambahkan [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) setelahnya untuk mengisolasi keadaan grafisnya.
1. Tambahan [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) untuk operasi gambar baru.
1. Buat [XForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/) dengan [XForm::CreateNewForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/createnewform/) dan daftarkan ke dalam kumpulan [Resources.Forms](https://reference.aspose.com/pdf/cpp/aspose.pdf/resources/get_forms/) halaman.
1. Tambahkan gambar ke sumber daya bentuk dengan [XImageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/add/).
1. Tambahkan [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/), [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/), [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/), dan [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) ke dalam stream konten formulir.
1. Gambar formulir di setiap posisi dengan [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/), [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/), [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/), dan [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) terpisah.
1. Kembalikan keadaan grafik halaman.
1. Simpan PDF keluaran dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) dan tutup stream gambar.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;


void DrawXForm(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto image = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample-cover.jpg"));
    auto page = document->get_Pages()->idx_get(1);
    auto contents = page->get_Contents();
    contents->Insert(1, MakeObject<GSave>());
    contents->Add(MakeObject<GRestore>());
    contents->Add(MakeObject<GSave>());
    auto form = XForm::CreateNewForm(page, document);
    page->get_Resources()->get_Forms()->Add(form);
    form->get_Contents()->Add(MakeObject<GSave>());
    form->get_Contents()->Add(MakeObject<ConcatenateMatrix>(200, 0, 0, 200, 0, 0));
    auto name = form->get_Resources()->get_Images()->Add(image);
    form->get_Contents()->Add(MakeObject<Do>(name));
    form->get_Contents()->Add(MakeObject<GRestore>());
    for (int y : {500, 300})
    {
        contents->Add(MakeObject<GSave>());
        contents->Add(MakeObject<ConcatenateMatrix>(1, 0, 0, 1, 100, y));
        contents->Add(MakeObject<Do>(form->get_Name()));
        contents->Add(MakeObject<GRestore>());
    }
    contents->Add(MakeObject<GRestore>());
    document->Save(outputFile);
    image->Close();
}
```
