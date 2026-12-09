---
title: "在 C++ 中填写复选框字段"
linktitle: "填写复选框字段"
type: docs
weight: 20
url: /zh/cpp/fill-check-box-fields/
description: "使用 Aspose.PDF 中的表单外观在 C++ 中填写复选框字段。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用表单外观填写复选框字段"
Abstract: "将 subscribe_newsletter 和 accept_terms 设置为导出值 Yes。"
---

为此任务使用 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)。以下示例保留原始 C++ 代码和 API 参考步骤。

## 填写复选框字段

将 subscribe_newsletter 和 accept_terms 设置为导出值 Yes。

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

void FillCheckBoxFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->FillField(u"subscribe_newsletter", String(u"Yes"));
    form->FillField(u"accept_terms", String(u"Yes"));
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
