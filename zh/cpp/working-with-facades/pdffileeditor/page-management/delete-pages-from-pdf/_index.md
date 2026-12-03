---
title: 在 C++ 中删除 PDF 页面
linktitle: 删除 PDF 页面
type: docs
weight: 20
url: /zh/cpp/delete-pages-from-pdf/
description: 使用 Aspose.PDF 中的 PdfFileEditor 外观在 C++ 中删除 PDF 页面。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 PdfFileEditor 外观删除 PDF 页面
Abstract: 删除第 2 页和第 4 页。
---

使用 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) 完成此任务。下面的示例保留了原始的 C++ 代码和 API 参考步骤。

## 删除 PDF 页面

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
