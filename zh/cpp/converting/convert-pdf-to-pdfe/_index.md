---
title: "用 C++ 转换并验证 PDF/E"
linktitle: "将 PDF 转换为 PDF/E"
type: docs
weight: 110
url: /zh/cpp/convert-pdf-to-pdfe/
description: "将 PDF 转换为 PDF/E-1，并根据 PDF/E-1 标准验证文档。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 C++ 将 PDF 导出为 PDF/E"
Abstract: "将文档转换为 PDF/E-1 并生成转换报告。验证现有 PDF 是否符合 PDF/E-1 标准，并打印结果而不修改它。"
---

将 PDF 转换为 PDF/E-1，并根据 PDF/E-1 标准验证文档。

在运行这些函数之前，配置 Aspose.PDF for C++ SDK。传入一个现有输入文件和可写入的目标路径；首先创建任何必需的输出目录。每个函数都是独立的示例，其选项不会传递给其他示例。

转换示例使用 `ConvertErrorAction::Delete`，它可以删除无法符合所选标准的元素。在依赖其合规性之前，请查看转换日志并验证保存的 PDF。示例不会检查 `Convert()` 的返回值。

## 将 PDF 转换为 PDF/E-1

使用 PdfFormat::PDF_E_1，生成 .log.xml 转换报告，并保存生成的 PDF。

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开输入的 PDF。
1. 从 `outputFile` 中推导 `.log.xml` 报告路径。
1. 使用 [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) 和 `ConvertErrorAction::Delete` 将其转换为 `PdfFormat::PDF_E_1`。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfE(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(logFile, PdfFormat::PDF_E_1, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## 验证 PDF/E-1 合规性

调用 Validate() 函数对 PDF_E_1 进行验证，并打印其布尔结果。outputFile 指定的是验证报告的名称，而非转换后的 PDF。输入文档不会被保存或修改。

1. 打开输入 PDF。
1. 使用报告路径和 [PdfFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/)::PDF_E_1 调用 [Document::Validate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/validate/)。
1. 打印文档是否符合规范。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <iostream>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ValidatePdfE(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		const bool isValid = document->Validate(outputFile, PdfFormat::PDF_E_1);
		std::cout << (isValid ? "Conforms to PDF/E." : "Does not conform to PDF/E.") << std::endl;
	}
}
```

## 相关转换指南

- [PDF 转换](/pdf/zh/cpp/converting/)
