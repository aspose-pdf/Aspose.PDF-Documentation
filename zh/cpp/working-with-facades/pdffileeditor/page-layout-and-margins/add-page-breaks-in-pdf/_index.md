---
title: "在 C++ 中为 PDF 添加分页符"
linktitle: "在 PDF 中添加分页符"
type: docs
weight: 20
url: /zh/cpp/add-page-breaks-in-pdf/
description: "在 PDF 中使用 Aspose.PDF 中的 PdfFileEditor 外观向 C++ 添加分页符。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 PdfFileEditor 外观向 PDF 添加分页符"
Abstract: "在第 1 页的 400 指定位置插入分页符。"
---

为此任务使用 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)。以下示例保留原始 C++ 代码和 API 参考步骤。

## 向 PDF 添加分页符

在第 1 页的 400 指定位置插入分页符。

1. 创建 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)。
1. 插入分页符并使用 [PdfFileEditor::AddPageBreak()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/addpagebreak/)。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddPageBreaksInPdf(String inputFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    pdfEditor->AddPageBreak(
        inputFile, outputFile,
        MakeArray<SharedPtr<PdfFileEditor::PageBreak>>({MakeObject<PdfFileEditor::PageBreak>(1, 400)}));
}
} // namespace  Facades::Examples::PDF_FileEditor
```
