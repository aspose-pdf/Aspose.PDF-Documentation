---
title: 在 C++ 中调整 PDF 页面内容大小
linktitle: 调整 PDF 页面内容大小
type: docs
weight: 30
url: /zh/cpp/resize-pdf-page-contents/
description: 在 C++ 中使用 Aspose.PDF 的 PdfFileEditor facade 调整 PDF 页面内容大小。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 PdfFileEditor Facade 调整 PDF 页面内容大小
Abstract: 使用尺寸 400 和 750 调整第 1 页和第 3 页的内容。如果 ResizeContents 返回 false，则抛出错误。使用每侧 10% 的基于百分比的边距调整第 1 页和第 2 页的内容。
---

使用 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) 完成此任务。下面的示例保留原始 C++ 代码和 API Reference 步骤。

## 调整 PDF 页面内容

使用尺寸 400 和 750 缩放第 1 页和第 3 页的内容。如果 ResizeContents 返回 false，则抛出错误。

1. 创建 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)。
1. 使用 [PdfFileEditor::ResizeContents()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/resizecontents/) 调整页面内容。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <stdexcept>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ResizePdfPageContents(String inputFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    if (!pdfEditor->ResizeContents(inputFile, outputFile, MakeArray<int32_t>({1, 3}), 400, 750))
    {
        throw std::runtime_error("Failed to resize PDF page contents.");
    }
}
} // namespace  Facades::Examples::PDF_FileEditor
```

## 使用百分比边距缩放内容

使用每侧 10 的百分比边距缩放第 1 页和第 2 页的内容。

1. 创建 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)。
1. 使用 [PdfFileEditor::ResizeContents()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/resizecontents/) 调整页面内容大小。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ResizePdfPageContents2(String inputFile, String outputFile)
{
    auto fileEditor = MakeObject<PdfFileEditor>();

    auto parameters = MakeObject<PdfFileEditor::ContentsResizeParameters>(

        PdfFileEditor::ContentsResizeValue::Percents(10),

        nullptr,

        PdfFileEditor::ContentsResizeValue::Percents(10),

        PdfFileEditor::ContentsResizeValue::Percents(10),

        nullptr,

        PdfFileEditor::ContentsResizeValue::Percents(10));

    fileEditor->ResizeContents(inputFile, outputFile, MakeArray<int32_t>({1, 2}), parameters);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
