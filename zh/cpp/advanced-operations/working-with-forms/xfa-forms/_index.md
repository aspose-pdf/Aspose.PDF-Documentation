---
title: 在 C++ 中将 XFA 表单转换为 AcroForms
linktitle: XFA 表单
type: docs
weight: 80
url: /zh/cpp/xfa-forms/
description: 使用 Aspose.PDF for C++ 将 XFA 表单转换为标准 AcroForm，并可选择忽略 NeedsRendering 标志。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中将 XFA 表单类型更改为标准 AcroForm
Abstract: 了解如何使用 Aspose.PDF for C++ 将 PDF 表单类型设置为 Standard。第二个示例在启用 IgnoreNeedsRendering 并保存转换后的文档之前检查 XFA 渲染标志。
---

## 将动态 XFA 表单转换

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 获取 [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) 并将其类型设置为 [FormType](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/formtype/)::Standard。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/FormType.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;

void ConvertDynamicXfaToAcroform(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Form()->set_Type(FormType::Standard);
    document->Save(outputFile);
}
```

## 通过 XFA 渲染标志检查进行转换

检查已转换的字段及其外观，尤其是在忽略渲染要求时

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 获取 [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) 并检查它不为 null。
1. 当 HasXfa 和 NeedsRendering 为 true 时，将 IgnoreNeedsRendering 设置为 true。
1. 将 Type 设置为 [FormType](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/formtype/)::Standard。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/FormType.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

void ConvertXfaFormWithIgnoreNeedsRendering(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto form = document->get_Form();

    if (form != nullptr)
    {
        if (form->get_HasXfa() && form->get_NeedsRendering())
        {
            form->set_IgnoreNeedsRendering(true);
        }
        form->set_Type(FormType::Standard);
    }

    document->Save(outputFile);
}
```
