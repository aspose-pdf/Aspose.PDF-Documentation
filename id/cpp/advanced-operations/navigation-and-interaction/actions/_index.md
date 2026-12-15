---
title: Bekerja dengan tindakan PDF dalam C++
linktitle: Tindakan
type: docs
weight: 20
url: /id/cpp/actions/
description: Tambahkan tindakan dokumen dan halaman, tombol navigasi, tombol cetak dan sembunyikan, serta tindakan pengiriman formulir menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Konfigurasi Tindakan PDF dan Tombol Interaktif dalam C++
Abstract: Buat tindakan dokumen dan halaman PDF dengan Aspose.PDF for C++. Contoh-contoh tersebut juga menambahkan kontrol navigasi serta tombol untuk mencetak, menyembunyikan kotak centang, dan mengirimkan data formulir.
---

Tindakan PDF disimpan dalam file output dan dijalankan ketika dipicu di penampil yang mendukung. Contoh JavaScript dan submit mengacu pada layanan lokal di http://localhost:3000. Menambahkan atau menghapus tindakan halaman memerlukan setidaknya tiga halaman input.

Konfigurasikan Aspose.PDF for C++ dan buat direktori output sebelum menjalankan contoh yang menyimpan file. cuplikan kode mempertahankan include sumber, parameter fungsi, koordinat, dan pengaturan tindakan, dengan header runner proyek dihilangkan.

## Menambahkan tindakan JavaScript pada dokumen

Atur aksi JavaScript untuk membuka, menyimpan, dan mencetak PDF. Meskipun nama fungsi, contoh ini membuat objek JavascriptAction alih-alih objek LaunchAction. URL menargetkan layanan lokal di http://localhost:3000..

1. Buka input PDF dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [JavascriptAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/javascriptaction/) untuk setiap skrip launchURL.
1. Tetapkan dokumen [OpenAction](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/set_openaction/).
1. Atur BeforeSaving dan BeforePrinting melalui [DocumentActionCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/documentactioncollection/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DocumentActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/JavascriptAction.h>
#include <Aspose.PDF.Cpp/PageActionCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void AddLaunchActions(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->set_OpenAction(MakeObject<JavascriptAction>(u"app.launchURL('http://localhost:3000/open');"));
    document->get_Actions()->set_BeforeSaving(
    MakeObject<JavascriptAction>(u"app.launchURL('http://localhost:3000/save');"));
    document->get_Actions()->set_BeforePrinting(
    MakeObject<JavascriptAction>(u"app.launchURL('http://localhost:3000/print');"));

    document->Save(outputFile);
}
```

## Menambahkan aksi pembukaan dan penutupan halaman

Memerlukan setidaknya tiga halaman dan mengonfigurasi tindakan di halaman 3. Membuka halaman tersebut menggunakan GoToAction dengan tujuan XYZ; menutupnya memanggil URL lokal melalui JavaScript.

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Periksa [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) count dan kembalikan jika jumlahnya kurang dari tiga.
1. Pilih halaman 3 dan buat [GoToAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotoaction/) dengan [XYZExplicitDestination](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/xyzexplicitdestination/) pada zoom 1.
1. Tetapkan OnOpen dan OnClose melalui [PageActionCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pageactioncollection/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DocumentActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToAction.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/JavascriptAction.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/XYZExplicitDestination.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageActionCollection.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void AddPageActions(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    if (document->get_Pages()->get_Count() < 3) {
        std::cout << "Error: The document does not have at least 3 pages." << std::endl;
        return;
    }

    auto page = document->get_Pages()->idx_get(3);
    auto action = MakeObject<GoToAction>(page);
    action->set_Destination(MakeObject<XYZExplicitDestination>(page, 0, page->get_PageInfo()->get_Height(), 1));
    page->get_Actions()->set_OnOpen(action);
    page->get_Actions()->set_OnClose(
    MakeObject<JavascriptAction>(u"app.launchURL('http://localhost:3000/page/3');"));

    document->Save(outputFile);
}
```

## Menghapus tindakan halaman

Hapus tindakan yang terlampir pada halaman 3. Jika PDF memiliki kurang dari tiga halaman, cetak pesan dan kembalikan tanpa menyimpan.

1. Buka [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). PDF input.
1. Periksa jumlah [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Pilih halaman 3 dan panggil [PageActionCollection::RemoveActions()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pageactioncollection/removeactions/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DocumentActionCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageActionCollection.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void RemovePageActions(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    if (document->get_Pages()->get_Count() < 3) {
        std::cout << "Error: The document does not have at least 3 pages." << std::endl;
        return;
    }

    auto page = document->get_Pages()->idx_get(3);
    page->get_Actions()->RemoveActions();

    document->Save(outputFile);
}
```

## Menambahkan tombol navigasi halaman

Tambahkan tombol Halaman Pertama, Halaman Sebelumnya, Halaman Berikutnya, dan Halaman Terakhir ke setiap halaman. Tombol pertama dan sebelumnya bersifat hanya-baca pada halaman pertama; tombol berikutnya dan terakhir bersifat hanya-baca pada halaman terakhir.

1. Buka input PDF dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterate melalui dokumen [Pages](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_pages/).
1. Buat empat objek [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) di setiap halaman dan konfigurasikan label serta tampilannya.
1. Setel ReadOnly pada batas dokumen melalui properti [Field](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/field/).
1. Tetapkan objek [NamedAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/namedaction/) untuk nilai [PredefinedAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/predefinedaction/) yang sesuai.
1. Tambahkan field-field dengan [Form::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/add/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Characteristics.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WidgetAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/NamedAction.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/PredefinedAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Forms;

void AddNavigationButtons(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    int totalPages = document->get_Pages()->get_Count();

    for (const auto& page : document->get_Pages()) {
        auto firstPageButton = MakeObject<ButtonField>(page, MakeObject<Rectangle>(10, 10, 110, 40, true));
        firstPageButton->set_PartialName(u"First Page");
        firstPageButton->set_Value(u"First Page");
        firstPageButton->get_Characteristics()->set_Border(Color::get_Red()->ToRgb());
        firstPageButton->get_Characteristics()->set_Background(Color::get_Orange()->ToRgb());
        firstPageButton->set_ReadOnly(document->get_Pages()->IndexOf(page) == 1);
        firstPageButton->get_Actions()->set_OnReleaseMouseBtn(
        MakeObject<NamedAction>(PredefinedAction::FirstPage));
        document->get_Form()->Add(System::StaticCast<Field>(firstPageButton));

        auto previousPageButton = MakeObject<ButtonField>(page, MakeObject<Rectangle>(120, 10, 220, 40, true));
        previousPageButton->set_PartialName(u"Previous Page");
        previousPageButton->set_Value(u"Previous Page");
        previousPageButton->get_Characteristics()->set_Border(Color::get_Red()->ToRgb());
        previousPageButton->get_Characteristics()->set_Background(Color::get_Orange()->ToRgb());
        previousPageButton->set_ReadOnly(document->get_Pages()->IndexOf(page) == 1);
        previousPageButton->get_Actions()->set_OnReleaseMouseBtn(
        MakeObject<NamedAction>(PredefinedAction::PrevPage));
        document->get_Form()->Add(System::StaticCast<Field>(previousPageButton));

        auto nextPageButton = MakeObject<ButtonField>(page, MakeObject<Rectangle>(230, 10, 330, 40, true));
        nextPageButton->set_PartialName(u"Next Page");
        nextPageButton->set_Value(u"Next Page");
        nextPageButton->get_Characteristics()->set_Border(Color::get_Red()->ToRgb());
        nextPageButton->get_Characteristics()->set_Background(Color::get_Orange()->ToRgb());
        nextPageButton->set_ReadOnly(document->get_Pages()->IndexOf(page) == totalPages);
        nextPageButton->get_Actions()->set_OnReleaseMouseBtn(
        MakeObject<NamedAction>(PredefinedAction::NextPage));
        document->get_Form()->Add(System::StaticCast<Field>(nextPageButton));

        auto lastPageButton = MakeObject<ButtonField>(page, MakeObject<Rectangle>(340, 10, 440, 40, true));
        lastPageButton->set_PartialName(u"Last Page");
        lastPageButton->set_Value(u"Last Page");
        lastPageButton->get_Characteristics()->set_Border(Color::get_Red()->ToRgb());
        lastPageButton->get_Characteristics()->set_Background(Color::get_Orange()->ToRgb());
        lastPageButton->set_ReadOnly(document->get_Pages()->IndexOf(page) == totalPages);
        lastPageButton->get_Actions()->set_OnReleaseMouseBtn(
        MakeObject<NamedAction>(PredefinedAction::LastPage));
        document->get_Form()->Add(System::StaticCast<Field>(lastPageButton));
    }

    document->Save(outputFile);
}
```

## Menambahkan tombol cetak

Buat tombol Cetak di halaman 1 dengan batas satu unit dan aksi bernama File_Print.

1. Buka input PDF dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) di halaman 1.
1. Tetapkan [NamedAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/namedaction/) dengan File_Print pada event release-mouse-button.
1. Konfigurasikan sebuah [Border](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/border/) dan tambahkan bidang melalui [Form::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/add/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Border.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WidgetAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/NamedAction.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/PredefinedAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Forms;

void AddNamedActionPrint(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);

    auto rect = MakeObject<Rectangle>(10, 10, 100, 40, true);
    auto printButton = MakeObject<ButtonField>(page, rect);
    printButton->set_PartialName(u"printButton");
    printButton->set_Value(u"Print");
    printButton->get_Actions()->set_OnReleaseMouseBtn(
    MakeObject<NamedAction>(PredefinedAction::File_Print));

    auto border = MakeObject<Border>(printButton);
    border->set_Width(1);
    printButton->set_Border(border);

    document->get_Form()->Add(printButton, 1);
    document->Save(outputFile);
}
```

## Menambahkan tombol untuk menyembunyikan kotak centang

Kumpulkan field checkbox dan buat tombol Sembunyikan Checkbox di halaman 1. Tombol ini menggunakan HideAction, meskipun nama fungsi sumbernya mencakup NamedAction.

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Kumpulkan objek [CheckboxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/checkboxfield/) dari formulir.
1. Buatlah [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) pada halaman 1.
1. Tetapkan [HideAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/hideaction/) yang menargetkan anotasi yang telah dikumpulkan dengan flag sembunyikan disetel ke true.
1. Tambahkan tombol dengan [Form::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/add/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/collections/list.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WidgetAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/CheckboxField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/HideAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Forms;

void AddNamedActionHide(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto checkboxes = MakeObject<System::Collections::Generic::List<SharedPtr<Annotation>>>();
    for (const auto& field : document->get_Form()) {
        if (System::ExplicitCast<CheckboxField>(field)) {
            checkboxes->Add(System::ExplicitCast<WidgetAnnotation>(field));
        }
    }

    auto rect = MakeObject<Rectangle>(10, 410, 140, 440, true);
    auto hideButton = MakeObject<ButtonField>(document->get_Pages()->idx_get(1), rect);
    hideButton->set_PartialName(u"HideButton");
    hideButton->set_Value(u"Hide Checkboxes");
	auto checkboxArray = checkboxes->ToArray();
	auto hideAction = MakeObject<HideAction>(checkboxArray, true);
    hideButton->get_Actions()->set_OnReleaseMouseBtn(hideAction);

    document->get_Form()->Add(hideButton, 1);
    document->Save(outputFile);
}
```

## Menambahkan tombol pengiriman formulir

Tambahkan tombol Kirim yang menargetkan http://localhost:3000/submit.. Aksi ini menggabungkan flag ExportFormat dan SubmitCoordinates. Membuat PDF ini tidak mengirimkan data apa pun.

1. Buka PDF masukan dengan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buatlah [SubmitFormAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/submitformaction/).
1. Konfigurasikan URL [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) dan tetapkan ke aksi.
1. Setel flag pada [SubmitFormAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/submitformaction/).
1. Buat [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/),, tetapkan aksi ke acara rilisnya, dan daftarkan ke [Form::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/add/).
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WidgetAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/SubmitFormAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Forms;

void AddSubmitAction(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto submitAction = MakeObject<SubmitFormAction>();
    auto submitUrl = MakeObject<FileSpecification>();
    submitUrl->set_FileSystem(u"URL");
    submitUrl->set_Name(u"http://localhost:8080/submit");
    submitAction->set_Url(submitUrl);
    submitAction->set_Flags(SubmitFormAction::ExportFormat | SubmitFormAction::SubmitCoordinates);

    auto rect = MakeObject<Rectangle>(10, 10, 100, 40, true);
    auto submitButton = MakeObject<ButtonField>(document->get_Pages()->idx_get(1), rect);
    submitButton->set_PartialName(u"SubmitButton");
    submitButton->set_Value(u"Submit");
    submitButton->get_Actions()->set_OnReleaseMouseBtn(submitAction);

    document->get_Form()->Add(submitButton, 1);
    document->Save(outputFile);
}
```
