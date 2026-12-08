---
title: Hapus Objek-X Formulir PDF dalam C++
linktitle: Hapus Objek-X Formulir
type: docs
weight: 70
url: /id/cpp/remove-form/
description: Hapus semua Objek-X Formulir atau sumber daya Pengetik yang dipilih dari halaman pertama PDF menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Hapus Sumber Daya Objek-X Formulir Halaman dengan C++
Abstract: Pelajari cara menghapus atau menghapus secara selektif sumber daya Objek-X Formulir halaman dengan Aspose.PDF for C++. Contoh-contoh ini beroperasi pada koleksi sumber daya halaman pertama, bukan dengan menghapus field interaktif AcroForm.
---

## Hapus Objek-X halaman pertama

Ini menghapus semua sumber daya Form XObject pada halaman 1, termasuk yang tidak mewakili bidang formulir interaktif.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Ambil [XFormCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/xformcollection/) dari sumber daya halaman 1.
1. Panggil Clear() pada koleksi tersebut.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>


using namespace System;
using namespace Aspose::Pdf;

void RemoveAllForms(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto forms = document->get_Pages()->idx_get(1)->get_Resources()->get_Forms();
    forms->Clear();
    document->Save(outputFile);
}
```

## Menghapus Objek XTypewriter yang cocok

Mengumpulkan nama-nama sebelum penghapusan menghindari perubahan pada koleksi saat sedang dilakukan enumerasi. Untuk menghapus field AcroForm berdasarkan nama, gunakan panduan Modifikasi AcroForm.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Lakukan enumerasi [XForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/) pada halaman 1.
1. Kumpulkan nama-nama sumber daya ketika IT adalah Typewriter dan Subtype adalah Form.
1. Hapus nama-nama yang telah dikumpulkan dari [XFormCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/xformcollection/).
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void RemoveSpecifiedForm(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto forms = document->get_Pages()->idx_get(1)->get_Resources()->get_Forms();
    std::vector<String> formNames;
    for (auto& form : forms)
    {
        if (String(u"Typewriter") == form->get_IT() && String(u"Form") == form->get_Subtype())
        {
            formNames.push_back(forms->GetFormName(form));
        }
    }
    for (auto& formName : formNames)
    {
        forms->Delete(formName);
    }
    document->Save(outputFile);
}
```
