---
title: "从 PDF 中删除页面（C++）"
linktitle: "从 PDF 中删除页面"
type: docs
weight: 20
url: /zh/cpp/delete-pages-from-pdf/
description: "使用 Aspose.PDF 中的 PdfFileEditor 门面，从 PDF 中删除页面（C++）"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 PdfFileEditor 门面从 PDF 中删除页面"
Abstract: "删除第 2 页和第 4 页。"
---

为此任务使用 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)。以下示例保留原始 C++ 代码和 API 参考步骤。

## 删除从 PDF 开始的页面

删除第 2 页和第 4 页。

1. 创建 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)。
1. 使用 [PdfFileEditor::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/delete/) 删除所选页面。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void DeletePagesFromPdf(String inputFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    pdfEditor->Delete(inputFile, MakeArray<int32_t>({2, 4}), outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
