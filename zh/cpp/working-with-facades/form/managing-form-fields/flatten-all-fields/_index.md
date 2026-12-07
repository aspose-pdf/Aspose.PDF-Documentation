---
title: 在 C++ 中扁平化所有字段
linktitle: 扁平化所有字段
type: docs
weight: 10
url: /zh/cpp/flatten-all-fields/
description: 在 C++ 中使用 Aspose.PDF 的 Form facade 将所有字段扁平化。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 Form Facade 将所有字段扁平化
Abstract: 在保存 PDF 之前，将所有表单字段扁平化为页面内容。
---

使用 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 完成此任务。下面的示例保留原始 C++ 代码和 API 参考步骤。

## 展平所有字段

在保存 PDF 之前，将所有表单字段扁平化为页面内容。

1. 创建 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [Form::FlattenAllFields()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/flattenallfields/) 将字段展平。
1. 使用 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)::`Save()`. 保存生成的 PDF。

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
