---
title: C++での添付ファイルの追加
linktitle: 添付ファイルの追加
type: docs
weight: 10
url: /ja/cpp/add-attachment/
description: PdfContentEditor ファサードを使用した C++ での添付ファイルの追加（Aspose.PDF）。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: PdfContentEditor ファサードを使用した添付ファイルの追加
Abstract: 提供されたファイルストリームを、そのファイル名とサンプルの説明文を使用して添付します。
---

このタスクには [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) を使用してください。以下の例では、元の C++ コードおよび API リファレンスの手順をそのまま保持しています。

## 添付ファイルの追加

提供されたファイルストリームを、そのファイル名とサンプルの説明文を使用して添付します。

1. [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/). の作成してください。
1. PDF 入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/). にバインドする
1. [PdfContentEditor::AddDocumentAttachment()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/adddocumentattachment/). でファイルを添付してください。
1. 結果の PDF を [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`. で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void AddAttachment(String inputFile, String attachmentFile, String outputFile)
	{
		auto editor = MakeObject<PdfContentEditor>();
		auto attachmentStream = System::IO::File::OpenRead(attachmentFile);

		editor->BindPdf(inputFile);
		editor->AddDocumentAttachment(attachmentStream, System::IO::Path::GetFileName(attachmentFile),
			u"Sample attachment.");
		editor->Save(outputFile);
	}
} // namespace Facades::Examples::PDF_ContentEditor
```
