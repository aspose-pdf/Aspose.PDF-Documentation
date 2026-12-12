---
title: PDF のページに余白を追加（C++）
linktitle: PDF のページに余白を追加
type: docs
weight: 10
url: /ja/cpp/add-margins-to-pdf-pages/
description: Aspose.PDF 内の PdfFileEditor ファサードを使用して、PDF のページに余白を追加（C++）
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: PdfFileEditor ファサードを使用して、PDF のページに余白を追加
Abstract: ページ1とページ3の各側に36ポイントの余白を適用します。
---

このタスクには [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) を使用してください。以下の例では、元のC++コードおよびAPIリファレンスの手順をそのまま保持しています。

## PDF のページに余白を追加

ページ1とページ3の各側に36ポイントの余白を適用します。

1. [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/). を作成してください。
1. [PdfFileEditor::AddMargins()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/addmargins/).でページ余白を適用してください。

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
