---
title: Membuat Stempel Gambar Sampel di C++
linktitle: Membuat Stempel Gambar Sampel
type: docs
weight: 10
url: /id/cpp/create-stamp-sample/
description: Membuat Stempel Gambar Sampel di C++ dengan fasad PdfContentEditor di Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Membuat Stempel Gambar Sampel dengan Fasad PdfContentEditor
Abstract: Tulis sebuah gambar PNG sampel, buat sebuah PDF satu halaman, dan terapkan stempel gambar dengan ID 1.
---

Gunakan [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) untuk tugas ini. Contoh-contoh di bawah ini mempertahankan kode C++ dan langkah-langkah Referensi API orisinalnya.

## Membuat sampel stempel

Tulis sebuah gambar PNG sampel, buat sebuah PDF satu halaman, dan terapkan stempel gambar dengan ID 1.

1. Buat [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/).
1. Buat atau buka [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dan siapkan halaman-halamannya seperti yang ditunjukkan.
1. Kaitkan input PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Kaitkan gambar stempel dengan [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/).
1. Tetapkan id stempel melalui [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) menggunakan nilai contoh yang diberikan.
1. Atur nomor halaman melalui [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) menggunakan contoh nilai yang diberikan.
1. Atur penempatan stempel dengan [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Terapkan stempel yang telah dikonfigurasi dengan [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Simpan PDF hasil dengan [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <drawing/bitmap.h>
#include <drawing/color.h>
#include <drawing/graphics.h>
#include <drawing/image.h>
#include <drawing/imaging/image_format.h>
#include <drawing/solid_brush.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void CreateStampSample(String imageFile, String outputFile)
	{
		auto image = MakeObject<System::Drawing::Bitmap>(120, 60);
		auto graphics = System::Drawing::Graphics::FromImage(image);
		graphics->Clear(System::Drawing::Color::get_White());
		graphics->FillRectangle(MakeObject<System::Drawing::SolidBrush>(System::Drawing::Color::get_Blue()), 10, 10, 100,
			40);
		image->Save(imageFile, System::Drawing::Imaging::ImageFormat::get_Png());
		auto document = MakeObject<Aspose::Pdf::Document>();
		document->get_Pages()->Add();
		auto stamper = MakeObject<Aspose::Pdf::Facades::PdfFileStamp>();
		stamper->BindPdf(document);
		auto stamp = MakeObject<Aspose::Pdf::Facades::Stamp>();
		stamp->BindImage(imageFile);
		stamp->set_StampId(1);
		stamp->set_PageNumber(1);
		stamp->SetOrigin(100, 400);
		stamper->AddStamp(stamp);
		stamper->Save(outputFile);
	}
} // namespace Facades::Examples::PDF_ContentEditor
```
