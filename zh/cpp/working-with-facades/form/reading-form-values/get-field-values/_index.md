---
title: "在 C++ 中获取字段值"
linktitle: "获取字段值"
type: docs
weight: 50
url: /zh/cpp/get-field-values/
description: "在 C++ 中使用 Aspose.PDF 的表单外观获取字段值。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用表单外观获取字段值"
Abstract: "枚举字段名称并打印每个字段的当前值。"
---

为此任务使用 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)。以下示例保留原始 C++ 代码和 API 参考步骤。

## 检查表单字段

枚举字段名称并打印每个字段的当前值。

1. 创建 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 通过 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 读取字段名称。
1. 使用 [Form::GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/getfield/) 读取每个字段的值。
1. 打印示例中显示的结果或诊断信息。

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_Form
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Form = Aspose::Pdf::Facades::Form;

void InspectFormFields(String inputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);

    for (auto fieldName : form->get_FieldNames())
    {
        std::cout << fieldName << " = " << form->GetField(fieldName) << std::endl;
    }
}
} // namespace Facades::Examples::PDF_Form
```
