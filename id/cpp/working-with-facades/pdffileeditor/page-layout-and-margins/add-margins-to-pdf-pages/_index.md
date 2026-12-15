---
title: Menambahkan Margin ke Halaman PDF dalam C++
linktitle: Menambahkan Margin ke Halaman PDF
type: docs
weight: 10
url: /id/cpp/add-margins-to-pdf-pages/
description: Menambahkan Margin ke Halaman PDF dalam C++ dengan fasad PdfFileEditor di Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Menambahkan Margin ke Halaman PDF dengan Fasad PdfFileEditor
Abstract: Menerapkan margin 36 poin di setiap sisi halaman 1 dan 3.
---

Gunakan [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) untuk tugas ini. Contoh-contoh di bawah ini tetap mempertahankan kode C++ dan langkah-langkah Referensi API asli.

## Menambahkan margin ke halaman PDF

Menerapkan margin 36 poin di setiap sisi halaman 1 dan 3.

1. Buat [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Terapkan margin halaman dengan [PdfFileEditor::AddMargins()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/addmargins/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileEditor
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void AddMarginsToPdfPages(String inputFile, String outputFile)
	{
		auto pdfEditor = MakeObject<PdfFileEditor>();
		pdfEditor->AddMargins(inputFile, outputFile, MakeArray<int32_t>({ 1, 3 }), 36, 36, 36, 36);
	}
} // namespace  Facades::Examples::PDF_FileEditor
```
