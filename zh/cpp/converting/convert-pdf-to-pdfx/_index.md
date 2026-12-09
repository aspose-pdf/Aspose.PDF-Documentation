---
title: "用 C++ 将 PDF 转换为 PDF/X"
linktitle: "将 PDF 转换为 PDF/X"
type: docs
weight: 115
url: /zh/cpp/convert-pdf-to-pdfx/
description: "使用转换选项、输出意图以及可选的 ICC 配置文件，将 PDF 转换为 PDF/X-4。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 C++ 将 PDF 导出为 PDF/X"
Abstract: "配置 PDF/X-4 转换，使用 FOGRA39 输出意图。本示例在预期文件与输入 PDF 同目录存在时，会使用 ICC 配置文件。"
---

使用转换选项、输出意图以及可选的 ICC 配置文件，将 PDF 转换为 PDF/X-4。

在运行这些函数之前，配置 Aspose.PDF for C++ SDK。传入一个现有输入文件和可写入的目标路径；首先创建任何必需的输出目录。每个函数都是独立的示例，其选项不会传递给其他示例。

转换示例使用 `ConvertErrorAction::Delete`，它可以删除无法符合所选标准的元素。在依赖其合规性之前，请查看转换日志并验证保存的 PDF。示例不会检查 `Convert()` 的返回值。

## 将 PDF 转换为 PDF/X-4

配置 PDF_X_4 转换及 FOGRA39 输出意图。若 ISOcoated_v2_eci.icc 文件存在于输入 PDF 旁边，则将其指定为 ICC 配置文件；否则示例将保持 IccProfileFileName 未设置。

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开输入的 PDF。
1. 使用报告路径、`PDF_X_4` 和 `ConvertErrorAction::Delete` 创建 [PdfFormatConversionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformatconversionoptions/)。
1. 若 `ISOcoated_v2_eci.icc` 文件存在于输入文件旁边，则将其路径赋值给 `IccProfileFileName`。
1. 将 `OutputIntent` 设置为一个以 `FOGRA39` 初始化的新 [OutputIntent](https://reference.aspose.com/pdf/cpp/aspose.pdf/outputintent/)。
1. 将选项传递给 [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/)。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/OutputIntent.h>
#include <system/io/file.h>
#include <Aspose.PDF.Cpp/PdfFormatConversionOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfX(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		auto options = MakeObject<PdfFormatConversionOptions>(logFile, PdfFormat::PDF_X_4, ConvertErrorAction::Delete);
		auto profile = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"ISOcoated_v2_eci.icc");
		if (System::IO::File::Exists(profile)) {
			options->set_IccProfileFileName(profile);
		}
		options->set_OutputIntent(MakeObject<OutputIntent>(u"FOGRA39"));
		document->Convert(options);
		document->Save(outputFile);
	}
}
```

## 相关转换指南

- [PDF 转换](/pdf/zh/cpp/converting/)
