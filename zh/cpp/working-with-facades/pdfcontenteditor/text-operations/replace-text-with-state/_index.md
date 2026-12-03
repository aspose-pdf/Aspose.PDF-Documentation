---
title: 在 C++ 中使用状态替换文本
linktitle: 使用状态替换文本
type: docs
weight: 50
url: /zh/cpp/replace-text-with-state/
description: 在 Aspose.PDF 中使用 PdfContentEditor 外观，在 C++ 中使用状态替换文本。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 PdfContentEditor 外观进行状态替换文本
Abstract: 使用蓝色、14 磅字体和 ReplaceAll 范围，将 software 替换为 SOFTWARE。
---

在此任务中使用 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)。下面的示例保留原始 C++ 代码和 API 参考步骤。

## 用状态替换文本

使用蓝色、14 磅字体和 ReplaceAll 范围，将 software 替换为 SOFTWARE。

1. 通过 [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) 配置文本外观。
1. 创建 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [PdfContentEditor::ReplaceText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/replacetext/) 替换匹配的文本。
1. 使用 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`. 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <Aspose.PDF.Cpp/Facades/ReplaceTextStrategy.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using namespace Aspose::Pdf::Text;
using PdfColor = Aspose::Pdf::Color;

void ReplaceTextWithState(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    auto textState = MakeObject<TextState>();
    textState->set_ForegroundColor(PdfColor::get_Blue());
    textState->set_FontSize(14);
    editor->get_ReplaceTextStrategy()->set_ReplaceScope(ReplaceTextStrategy::Scope::ReplaceAll);
    editor->ReplaceText(u"software", u"SOFTWARE", textState);
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
