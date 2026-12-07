---
title: 在 C++ 中设置字段对齐
linktitle: 设置字段对齐
type: docs
weight: 30
url: /zh/cpp/set-field-alignment/
description: 使用 Aspose.PDF 中的 FormEditor 外观在 C++ 中设置字段对齐。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 FormEditor 外观设置字段对齐
Abstract: 将 First Name 中的文本居中。
---

使用 [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) 完成此任务。以下示例保留原始 C++ 代码和 API 参考步骤。

## 设置字段对齐

将 First Name 中的文本居中。

1. 创建 [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)。
1. 将 PDF 输入与 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) 绑定。
1. 使用 [FormEditor::SetFieldAlignment()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/setfieldalignment/) 设置字段对齐。
1. 使用 [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/) 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <Aspose.PDF.Cpp/Facades/FormFieldFacade.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SetFieldAlignment(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->SetFieldAlignment(u"First Name", FormFieldFacade::AlignCenter);
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
