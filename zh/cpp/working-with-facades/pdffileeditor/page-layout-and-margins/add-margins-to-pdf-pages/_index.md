---
title: 在 C++ 中为 PDF 页面添加边距
linktitle: 为 PDF 页面添加边距
type: docs
weight: 10
url: /zh/cpp/add-margins-to-pdf-pages/
description: 在 C++ 中使用 Aspose.PDF 的 PdfFileEditor 外观为 PDF 页面添加边距。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 PdfFileEditor 外观为 PDF 页面添加边距
Abstract: 在第 1 页和第 3 页的每一侧应用 36 点的边距。
---

使用 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) 完成此任务。以下示例保留原始 C++ 代码和 API 参考步骤。

## 为 PDF 页面添加页边距

在第 1 页和第 3 页的每一侧应用 36 点的边距。

1. 创建 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)。
1. 使用 [PdfFileEditor::AddMargins()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/addmargins/) 应用页面边距。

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
