---
title: 在 C++ 中简单替换文本
linktitle: 简单替换文本
type: docs
weight: 40
url: /zh/cpp/replace-text-simple/
description: 使用 Aspose.PDF 中的 PdfContentEditor 外观在 C++ 中进行简单的文本替换。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 PdfContentEditor 外观进行简单的文本替换
Abstract: 设置 ReplaceAll 范围，将 33 替换为后跟空格的 XXXIII。
---

使用 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) 完成此任务。下面的示例保留了原始的 C++ 代码和 API 参考步骤。

## 简单替换文本

设置 ReplaceAll 范围，将 33 替换为后跟空格的 XXXIII。

1. 创建 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 将匹配的文本替换为 [PdfContentEditor::ReplaceText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/replacetext/)。
1. 使用 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`. 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <Aspose.PDF.Cpp/Facades/ReplaceTextStrategy.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ReplaceTextSimple(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->get_ReplaceTextStrategy()->set_ReplaceScope(ReplaceTextStrategy::Scope::ReplaceAll);
    editor->ReplaceText(u"33", u"XXXIII ");
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
