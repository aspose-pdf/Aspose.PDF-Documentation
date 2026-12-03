---
title: 在 C++ 中移动字段
linktitle: 移动字段
type: docs
weight: 50
url: /zh/cpp/move-field/
description: 在 C++ 中使用 Aspose.PDF 的 FormEditor 外观移动字段。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 FormEditor 外观移动字段
Abstract: 将 Country 移动到矩形 (200, 600, 280, 620)。
---

使用 [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) 完成此任务。下面的示例保留原始 C++ 代码和 API 参考步骤。

## 移动字段

将 Country 移动到矩形 (200, 600, 280, 620)。

1. 创建 [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)。
1. 将 PDF 输入与 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) 绑定。
1. 使用 [FormEditor::MoveField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/movefield/) 设置字段矩形。
1. 使用 [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/) 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void MoveField(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->MoveField(u"Country", 200, 600, 280, 620);
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
