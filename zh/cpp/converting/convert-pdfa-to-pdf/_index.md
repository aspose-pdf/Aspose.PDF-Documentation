---
title: "将 PDF/A 转换为标准 PDF（C++）"
linktitle: "将 PDF/A 转换为 PDF"
type: docs
weight: 120
url: /zh/cpp/convert-pdfa-to-pdf/
description: "删除 PDF/A 合规性信息，并使用 Aspose.PDF 在 C++ 中保存为标准 PDF 文档。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "删除 PDF/A 合规性信息，并在 C++ 中保存为普通 PDF 文件。"
Abstract: "学习如何打开现有 PDF/A 文档，并使用 Aspose.PDF for C++ 删除其合规性信息。示例使用 Document API 将结果保存为普通 PDF 文档。"
---

使用 Aspose.PDF for C++ 从现有 PDF/A 文档中删除 PDF/A 合规性信息，并将结果保存为普通 PDF 文档。以下示例使用 Document API 而非特定格式的加载选项。

## 删除 PDF/A 合规性信息

打开一个 PDF/A 文档，在保存前删除其 PDF/A 合规性信息。

此操作会删除 PDF/A 合规性信息，但不会将文档转换为另一种存档 PDF 标准。

1. 将输入的 PDF/A 文件作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 调用 [RemovePdfaCompliance()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/removepdfacompliance/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存输出文件。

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
