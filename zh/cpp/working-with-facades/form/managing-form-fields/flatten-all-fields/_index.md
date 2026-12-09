---
title: "在 C++ 中展平所有字段"
linktitle: "展平所有字段"
type: docs
weight: 10
url: /zh/cpp/flatten-all-fields/
description: "使用 Aspose.PDF 中的 Form 面板在 C++ 中展平所有字段。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 Form 面板展平所有字段"
Abstract: "在保存 PDF 前，将所有表单字段展平为页面内容。"
---

为此任务使用 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)。以下示例保留原始 C++ 代码和 API 参考步骤。

## 展平所有字段

在保存 PDF 前，将所有表单字段展平为页面内容。

1. 创建 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [Form::FlattenAllFields()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/flattenallfields/) 展平字段。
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

void FlattenAllFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->FlattenAllFields();
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
