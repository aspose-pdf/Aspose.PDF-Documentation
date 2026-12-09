---
title: "在 C++ 中获取 PDF 查看器偏好设置"
linktitle: "获取 PDF 查看者首选项"
type: docs
weight: 20
url: /zh/cpp/get-viewer-preferences/
description: "使用 PdfContentEditor 门面在 Aspose.PDF 中获取 PDF 查看者首选项。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 PdfContentEditor 门面获取 PDF 查看者首选项"
Abstract: "打印当前的查看者首选项标志。"
---

为此任务使用 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)。以下示例保留原始 C++ 代码和 API 参考步骤。

## 获取查看者首选项

打印当前的查看者首选项标志。

1. 创建 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [PdfContentEditor::GetViewerPreference()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/getviewerpreference/) 读取查看器标志。
1. 打印示例中显示的结果或诊断信息。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetViewerPreferences(String inputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    std::cout << "Current viewer preference: " << editor->GetViewerPreference() << std::endl;
}
} // namespace Facades::Examples::PDF_ContentEditor
```
