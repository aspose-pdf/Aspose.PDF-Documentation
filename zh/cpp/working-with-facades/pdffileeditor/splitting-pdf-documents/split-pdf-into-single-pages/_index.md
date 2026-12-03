---
title: 在 C++ 中将 PDF 拆分为单页
linktitle: 将 PDF 拆分为单页
type: docs
weight: 30
url: /zh/cpp/split-pdf-into-single-pages/
description: 在 Aspose.PDF 中使用 PdfFileEditor 门面在 C++ 中将 PDF 拆分为单页。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 PdfFileEditor 门面将 PDF 拆分为单页
Abstract: 使用 outputFilePattern 将 PDF 拆分为单页。
---

使用 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) 完成此任务。下面的示例保留原始 C++ 代码和 API 参考步骤。

## 将 PDF 拆分为单页

使用 outputFilePattern 将 PDF 拆分为单页。

1. 创建 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)。
1. 使用 [PdfFileEditor::SplitToPages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/splittopages/) 编写单个页面文件。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SplitPdfIntoSinglePages(String inputFile, String outputFilePattern)
{
    auto pdfFileEditor = MakeObject<PdfFileEditor>();
    pdfFileEditor->SplitToPages(inputFile, outputFilePattern);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
