---
title: Lampirkan ZUGFeRD faktur XML ke dalam PDF
linktitle: Lampirkan ZUGFeRD ke PDF
type: docs
weight: 10
url: /id/cpp/attach-zugferd/
description: Lampirkan faktur XML ke dalam PDF di C++, konfigurasikan metadata berkas terkait, dan konversikan dokumen menjadi PDF/A-3A.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Lampirkan Faktur XML dengan Metadata Berkas Terkait di C++
Abstract: Pelajari cara menyematkan berkas faktur XML yang sudah ada ke dalam PDF menggunakan Aspose.PDF for C++. Konfigurasikan tipe MIME lampiran dan hubungan berkas terkait, lalu konversikan dokumen menjadi PDF/A-3A.
---

Sematkan faktur XML yang sudah ada ke dalam PDF menggunakan Aspose.PDF for C++. Contoh ini mengatur tipe MIME lampiran dan hubungan berkas terkait, menambahkan XML ke dalam dokumen, serta mengonversi hasilnya menjadi PDF/A-3A.

## Melampirkan invoice XML dan ubah menjadi PDF/A-3A

Bersihkan invoice PDF yang sudah ada beserta data XML-nya. Konfigurasikan proyek Anda agar menyertakan dan menghubungkan Aspose.PDF for C++, serta buat direktori output sebelum menjalankan fungsi tersebut.

1. Buka PDF sumber sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) dengan path file XML dan deskripsi.
1. Atur tipe MIME ke text/xml pada [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/).
1. Atur [AFRelationship](https://reference.aspose.com/pdf/cpp/aspose.pdf/afrelationship/) ke Alternative.
1. Tambahkan lampiran dengan [EmbeddedFileCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/add/) menggunakan kunci faktur.
1. Turunkan jalur log konversi dari jalur file keluaran.
1. Panggil [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) dengan [PdfFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/) diatur ke PDF_A_3A dan [ConvertErrorAction](https://reference.aspose.com/pdf/cpp/aspose.pdf/converterroraction/) diatur ke Delete.
1. Simpan PDF keluaran dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).


```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/AFRelationship.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>

using namespace System;
using namespace Aspose::Pdf;

namespace AttachZugferdExamples
{
	void AttachInvoiceZugferdFormat(System::String inputFile, System::String invoiceFile, System::String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		String description = u"Invoice metadata conforming to ZUGFeRD standard";
		auto fileSpecification = MakeObject<FileSpecification>(invoiceFile, description);

		fileSpecification->set_MIMEType(u"text/xml");
		fileSpecification->set_AFRelationship(AFRelationship::Alternative);
		document->get_EmbeddedFiles()->Add(u"factur", fileSpecification);

		String logPath = outputFile.Replace(u".pdf", u"_log.xml");
		document->Convert(logPath, PdfFormat::PDF_A_3A, ConvertErrorAction::Delete);
		document->Save(outputFile);

		std::cout << "ZUGFeRD invoice attached to " << outputFile << std::endl;
	}
}
```
