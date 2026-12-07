---
title: 在 C++ 中重命名表单字段
linktitle: 重命名表单字段
type: docs
weight: 30
url: /zh/cpp/rename-form-fields/
description: 在 C++ 中使用 Aspose.PDF 的 Form facade 重命名表单字段。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 Form Facade 重命名表单字段
Abstract: 将 First Name 和 Last Name 重命名为 NewFirstName 和 NewLastName。
---

使用 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 完成此任务。下面的示例保留原始 C++ 代码和 API Reference 步骤。

## 重命名表单字段

将 First Name 和 Last Name 重命名为 NewFirstName 和 NewLastName。

1. 创建 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [Form::RenameField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/renamefield/) 重命名字段。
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

void RenameFormFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->RenameField(u"First Name", u"NewFirstName");
    form->RenameField(u"Last Name", u"NewLastName");
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
