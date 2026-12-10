---
title: 在 C++ 中清除 PDF 元数据
linktitle: 清除 PDF 元数据
type: docs
weight: 10
url: /zh/cpp/clear-pdf-metadata/
description: 使用 Aspose.PDF 中的 PdfFileInfo 外观在 C++ 中清除 PDF 元数据。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 PdfFileInfo Facade 清除 PDF 元数据
Abstract: 清除文档信息，保存输出，并关闭 PdfFileInfo。
---

使用 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) 完成此任务。下面的示例保留原始 C++ 代码和 API 参考步骤。

## 清除 PDF 元数据

清除文档信息，保存输出，并关闭 PdfFileInfo。

1. 使用输入 PDF 路径创建 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)。
1. 使用 [PdfFileInfo::ClearInfo()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/clearinfo/) 清除文档信息。
1. 使用 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Save()`. 保存生成的 PDF。
1. 使用 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()`. 关闭门面。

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
