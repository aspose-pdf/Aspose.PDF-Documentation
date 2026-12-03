---
title: 在 C++ 中删除字段
linktitle: 删除字段
type: docs
weight: 60
url: /zh/cpp/remove-field/
description: 使用 Aspose.PDF 中的 FormEditor 门面在 C++ 中删除字段。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 FormEditor 门面删除字段
Abstract: 从 PDF 中删除 Country 字段。
---

使用 [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) 完成此任务。下面的示例保留原始 C++ 代码和 API 参考步骤。

## 删除字段

从 PDF 中删除 Country 字段。

1. 创建 [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)。
1. 将 PDF 输入与 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) 绑定。
1. 使用 [FormEditor::RemoveField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/removefield/) 删除字段。
1. 使用 [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/) 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void RemoveField(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->RemoveField(u"Country");
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
