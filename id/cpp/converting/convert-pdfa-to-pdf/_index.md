---
title: Konversi PDF/A ke PDF standar dalam C++
linktitle: Konversi PDF/A ke PDF
type: docs
weight: 120
url: /id/cpp/convert-pdfa-to-pdf/
description: Hapus informasi kepatuhan PDF/A dan simpan dokumen PDF standar dalam C++ menggunakan Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Hapus Informasi Kepatuhan PDF/A dan Simpan PDF Reguler dalam C++
Abstract: Pelajari cara membuka dokumen PDF/A yang sudah ada dan menghapus informasi kepatuhannya menggunakan Aspose.PDF for C++. Contoh ini menggunakan Document API untuk menyimpan hasil sebagai PDF reguler.
---

Gunakan Aspose.PDF for C++ untuk menghapus informasi kepatuhan PDF/A dari dokumen PDF/A yang sudah ada dan menyimpan hasil sebagai PDF reguler. Contoh berikut menggunakan Document API daripada opsi pemuatan khusus format tertentu.

## Menghapus informasi kepatuhan PDF/A

Buka dokumen PDF/A dan hapus informasi kepatuhan PDF/A-nya sebelum menyimpan.

Operasi ini menghapus informasi kepatuhan PDF/A. Operasi ini tidak mengonversi dokumen ke standar PDF arsip lainnya.

1. Buka file PDF/A input sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Panggil [RemovePdfaCompliance()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/removepdfacompliance/).
1. Simpan file output dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertPDFAtoPDF(String path_infile, String path_outfile)
	{
		auto document = MakeObject<Document>(path_infile);
		// Remove PDF/A compliance information
		document->RemovePdfaCompliance();
		// Save updated document
		document->Save(path_outfile);
	}
}
```
