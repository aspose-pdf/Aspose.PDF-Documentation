---
title: "使用 C++ 创建 PDF 小册子"
linktitle: "创建 PDF 小册子"
type: docs
weight: 20
url: /zh/cpp/create-pdf-booklet/
description: "使用 C++ 创建 PDF 小册子，并使用位于 Aspose.PDF 中的 PdfFileEditor 外观。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 PdfFileEditor 外观创建 PDF 小册子"
Abstract: "使用默认的 MakeBooklet 重载创建小册子输出。创建小册子，如果 MakeBooklet 返回 false，则打印失败消息。"
---

为此任务使用 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)。以下示例保留原始 C++ 代码和 API 参考步骤。

## 创建 PDF 小册子

使用默认的 MakeBooklet 重载创建小册子输出。

1. 创建 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)。
1. 使用 [PdfFileEditor::MakeBooklet()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/makebooklet/) 生成小册子输出。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CreatePdfBooklet(String inputFile, String outputFile)
{
    auto bookletMaker = MakeObject<PdfFileEditor>();
    bookletMaker->MakeBooklet(inputFile, outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```

## 尝试创建 PDF 小册子

创建小册子，如果 MakeBooklet 返回 false 则打印失败消息。

1. 创建 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)。
1. 使用 [PdfFileEditor::MakeBooklet()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/makebooklet/) 生成小册子输出。
1. 打印示例中显示的结果或诊断信息。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <iostream>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void TryCreatePdfBooklet(String inputFile, String outputFile)
{
    auto bookletMaker = MakeObject<PdfFileEditor>();
    if (!bookletMaker->MakeBooklet(inputFile, outputFile))
    {
        std::cout << "Failed to create booklet." << std::endl;
    }
}
} // namespace  Facades::Examples::PDF_FileEditor
```
