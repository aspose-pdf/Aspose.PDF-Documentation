---
title: "在 C++ 中填充文本字段"
linktitle: "填写文本字段"
type: docs
weight: 10
url: /zh/cpp/fill-text-fields/
description: "使用 Aspose.PDF 中的 Form 面向对象接口在 C++ 中填充文本字段。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 Form 面向对象接口填充文本字段"
Abstract: "使用示例联系信息填充姓名、地址和电子邮件。"
---

为此任务使用 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)。以下示例保留原始 C++ 代码和 API 参考步骤。

## 填充文本字段

使用示例联系信息填充姓名、地址和电子邮件。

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

void FillTextFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->FillField(u"name", String(u"John Doe"));
    form->FillField(u"address", String(u"123 Main St, Anytown, USA"));
    form->FillField(u"email", String(u"john.doe@example.com"));
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
