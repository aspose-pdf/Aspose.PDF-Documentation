---
title: Hapus Metadata PDF dalam C++
linktitle: Hapus Metadata PDF
type: docs
weight: 10
url: /id/cpp/clear-pdf-metadata/
description: Hapus Metadata PDF dalam C++ dengan facade PdfFileInfo di Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Hapus Metadata PDF dengan Facade PdfFileInfo
Abstract: Hapus informasi dokumen, simpan hasil keluaran, dan tutup PdfFileInfo.
---

Gunakan [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) untuk tugas ini. Contoh-contoh di bawah ini tetap mempertahankan kode C++ dan langkah-langkah Referensi API asli.

## Hapus metadata PDF

Hapus informasi dokumen, simpan hasil keluaran, dan tutup PdfFileInfo.

1. Buat [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) dengan jalur PDF masukan.
1. Hapus informasi dokumen dengan [PdfFileInfo::ClearInfo()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/clearinfo/).
1. Simpan PDF hasil dengan [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Save()`.
1. Tutup fasad dengan [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileInfo
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void ClearPdfMetadata(String inputFile, String outputFile)
	{
		auto pdfInfo = MakeObject<PdfFileInfo>(inputFile);
		pdfInfo->ClearInfo();
		pdfInfo->Save(outputFile);
		pdfInfo->Close();
	}
} // namespace Facades::Examples::PDF_FileInfo
```
