---
title: 在 C++ 中创建 ComboBox 字段
linktitle: 创建 ComboBox 字段
type: docs
weight: 20
url: /zh/cpp/create-combobox-field/
description: 在 C++ 中使用 Aspose.PDF 的 FormEditor 外观创建 ComboBox 字段。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 FormEditor 外观创建 ComboBox 字段
Abstract: 在第 1 页创建 combobox1 并添加 Australia 和 New Zealand 选项。
---

使用 [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) 完成此任务。以下示例保留原始 C++ 代码和 API 参考步骤。

## 创建组合框字段

在第 1 页创建 combobox1 并添加 Australia 和 New Zealand 选项。

1. 创建 [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)。
1. 将 PDF 输入与 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) 绑定。
1. 使用 [FormEditor::AddField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/addfield/) 创建字段。
1. 使用 [FormEditor::AddListItem()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/addlistitem/) 添加选择项。
1. 使用 [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/) 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/FieldType.h>
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CreateComboBoxField(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->AddField(FieldType::ComboBox, u"combobox1", u"Australia", 1, 230, 498, 350, 514);
    editor->AddListItem(u"combobox1", MakeArray<String>({u"Australia", u"Australia"}));
    editor->AddListItem(u"combobox1", MakeArray<String>({u"New Zealand", u"New Zealand"}));
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
