---
title: "用 C++ 将 OFD、EPS 和 PCL 转换为 PDF"
linktitle: "将 OFD、EPS 和 PCL 转换为 PDF"
type: docs
weight: 85
url: /zh/cpp/convert-additional-files-to-pdf/
description: "加载 OFD、EPS 和 PCL 文件，使用特定格式的选项并保存为 PDF。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 C++ 将 OFD、EPS 和 PCL 导出为 PDF"
Abstract: "为 OFD 和 PCL 输入使用专用加载选项，或为 EPS 使用 PostScript 加载选项。PCL 示例在保存 PDF 之前启用错误抑制。"
---

加载 OFD、EPS 和 PCL 文件，使用特定格式的选项并保存为 PDF。

在运行这些函数之前，配置 Aspose.PDF for C++ SDK。传入一个现有输入文件和可写入的目标路径；首先创建任何必需的输出目录。每个函数都是独立的示例，其选项不会传递给其他示例。

对于文本、LaTeX、Markdown、PostScript、XPS 和 XML（使用 XSL-FO），请参见 [将其他文件格式转换为 PDF](/pdf/zh/cpp/convert-other-files-to-pdf/)。

## 将 OFD 转换为 PDF

使用 OfdLoadOptions 加载 OFD 文档。

1. 创建 [OfdLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/ofdloadoptions/)。
1. 使用加载选项将 `inputFile` 加载到 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。


```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/OFD/OfdLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertOfdToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<OfdLoadOptions>();
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## 将 EPS 转换为 PDF

使用 PsLoadOptions 加载封装式 PostScript 文档。

1. 创建 [PsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/psloadoptions/)。
1. 使用加载选项将 `inputFile` 加载到 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PsLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertEpsToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<PsLoadOptions>();
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## 将 PCL 转换为 PDF

在加载 PCL 文件之前，将 PclLoadOptions::SupressErrors 设置为 true。示例中会抑制 PCL 转换错误。

1. 创建 [PclLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pclloadoptions/)。
1. 在 [PclLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pclloadoptions/) 中将 `SupressErrors` 设置为 `true`。
1. 使用加载选项将 `inputFile` 加载到 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PclLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPclToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<PclLoadOptions>();
		options->SupressErrors = true;
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## 相关转换指南

- [PDF 转换](/pdf/zh/cpp/converting/)
