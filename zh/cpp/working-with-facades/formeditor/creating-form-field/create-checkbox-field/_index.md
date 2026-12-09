---
title: "在 C++ 中创建复选框字段"
linktitle: "创建复选框字段"
type: docs
weight: 10
url: /zh/cpp/create-checkbox-field/
description: "在 C++ 中创建复选框字段，使用 FormEditor 门面接口，位于 Aspose.PDF。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 FormEditor 门面接口创建复选框字段"
Abstract: "在第 1 页添加 checkbox1，设置其名称、标题和矩形区域。"
---

为此任务使用 [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)。以下示例保留原始 C++ 代码和 API 参考步骤。

## 创建复选框字段

在第 1 页添加 checkbox1，设置其名称、标题和矩形区域。

1. 创建 [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [FormEditor::AddField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/addfield/) 创建字段。
1. 将生成的 PDF 保存为 [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/)。

```cpp
#include <Aspose.PDF.Cpp/Facades/FieldType.h>
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CreateCheckBoxField(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->AddField(FieldType::CheckBox, u"checkbox1", u"Check Box 1", 1, 240, 498, 256, 514);
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
