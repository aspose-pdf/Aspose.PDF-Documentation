---
title: 在 C++ 中更改 PDF 查看器首选项
linktitle: 更改 PDF 查看器首选项
type: docs
weight: 10
url: /zh/cpp/change-viewer-preferences/
description: 在 Aspose.PDF 中使用 PdfContentEditor 门面，在 C++ 中更改 PDF 查看器首选项。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 PdfContentEditor 门面更改 PDF 查看器首选项
Abstract: 读取现有的 viewer-preference 标志，并设置表示为 1 的附加位。
---

使用 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) 完成此任务。下面的示例保留原始 C++ 代码和 API 参考步骤。

## 更改查看器首选项

读取现有的 viewer-preference 标志，并设置表示为 1 的附加位。

1. 创建 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [PdfContentEditor::ChangeViewerPreference()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/changeviewerpreference/) 设置查看器标志。
1. 使用 [PdfContentEditor::GetViewerPreference()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/getviewerpreference/) 读取查看器标志。
1. 使用 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`. 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ChangeViewerPreferences(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->ChangeViewerPreference(editor->GetViewerPreference() | 1);
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
