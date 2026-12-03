---
title: 在 C++ 中按 ID 移动印章
linktitle: 按 ID 移动印章
type: docs
weight: 80
url: /zh/cpp/move-stamp-by-id-example/
description: 在 C++ 中使用 Aspose.PDF 的 PdfContentEditor 门面按 ID 移动印章。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 PdfContentEditor 门面按 ID 移动印章
Abstract: 将第 1 页的印章 ID 1 移动到 (200, 200)。
---

使用 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) 完成此任务。以下示例保留原始 C++ 代码和 API 参考步骤。

## 按 ID 移动印章

将第 1 页的印章 ID 1 移动到 (200, 200)。

1. 创建 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)。
1. 将 PDF 输入与 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) 绑定。
1. 使用 [PdfContentEditor::MoveStampById()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/movestampbyid/) 按标识符移动印章。
1. 使用 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`. 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void MoveStampById(String inputFile, String outputFile)
{
    auto pdfContentEditor = MakeObject<PdfContentEditor>();

    pdfContentEditor->BindPdf(inputFile);

    int pageId = 1;
    int stampId = 1;
    double x = 200;
    double y = 200;

    pdfContentEditor->MoveStampById(pageId, stampId, x, y);

    pdfContentEditor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
