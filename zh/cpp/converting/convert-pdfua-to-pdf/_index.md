---
title: 在 C++ 中删除 PDF/UA 合规性信息
linktitle: 将 PDF/UA 转换为 PDF
type: docs
weight: 130
url: /zh/cpp/convert-pdfua-to-pdf/
description: 从现有文档中删除 PDF/UA 合规性信息并保存结果。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 C++ 将 PDF/UA 导出为 PDF
Abstract: 打开 PDF/UA 文档，删除其合规性信息，并将其保存为 PDF。此操作并未本身删除所有文档标签。
---

从现有文档中删除 PDF/UA 合规性信息并保存结果。

在运行这些函数之前，配置 C++ SDK 的 Aspose.PDF for C++。传入现有的输入文件和可写的目标路径；请先创建任何必需的输出目录。每个函数都是独立的示例，其选项不会传递到其他示例。

## 删除 PDF/UA 合规信息

在保存之前调用 RemovePdfUaCompliance()。删除合规信息本身并不会删除所有文档标签。

1. 打开输入的 PDF/UA 文档。
1. 调用 [Document::RemovePdfUaCompliance()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/removepdfuacompliance/)。
1. 将结果另存为 PDF。

```cpp
#include <Aspose.PDF.Cpp/Document.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfUaToPdf(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	document->RemovePdfUaCompliance();
	document->Save(outputFile);
}
}
```

## 相关转换指南

- [PDF 转换 ](/pdf/zh/cpp/converting/)
