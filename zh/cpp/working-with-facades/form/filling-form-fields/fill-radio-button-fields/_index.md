---
title: "在 C++ 中填充单选按钮字段"
linktitle: "填写单选按钮字段"
type: docs
weight: 30
url: /zh/cpp/fill-radio-button-fields/
description: "使用 Aspose.PDF 中的 Form 面板在 C++ 中填充单选按钮字段。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 Form 面板填充单选按钮字段"
Abstract: "在性别字段中选择索引 0 的选项。"
---

为此任务使用 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)。以下示例保留原始 C++ 代码和 API 参考步骤。

## 填充单选按钮字段

在性别字段中选择索引 0 的选项。

1. 创建 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 请用 [Form::FillField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/fillfield/) 填充命名字段。
1. 使用 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)::`Save()` 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Form
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Form = Aspose::Pdf::Facades::Form;

void FillRadioButtonFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->FillField(u"gender", 0);
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
