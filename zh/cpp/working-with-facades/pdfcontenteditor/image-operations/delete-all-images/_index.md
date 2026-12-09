---
title: "从 C++ 中的 PDF 删除所有图像"
linktitle: "从 PDF 删除所有图像"
type: docs
weight: 10
url: /zh/cpp/delete-all-images/
description: "在 C++ 中，使用 Aspose.PDF 中的 PdfContentEditor 外观类从 PDF 删除所有图像"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 PdfContentEditor 外观类从 PDF 删除所有图像"
Abstract: "无参数调用 DeleteImage()以从绑定的 PDF 中删除图像。"
---

为此任务使用 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)。以下示例保留原始 C++ 代码和 API 参考步骤。

## 删除图像

无参数调用 DeleteImage()以从绑定的 PDF 中删除图像。

1. 创建 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [PdfContentEditor::DeleteImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/deleteimage/) 删除图像。
1. 使用 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()` 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void DeleteImages(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->DeleteImage();
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
