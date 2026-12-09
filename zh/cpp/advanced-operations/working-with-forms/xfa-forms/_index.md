---
title: "使用 C++ 将 XFA 表单转换为 AcroForms"
linktitle: "XFA 表单"
type: docs
weight: 80
url: /zh/cpp/xfa-forms/
description: "将 XFA 表单转换为标准 AcroForm，并可选地使用 Aspose.PDF for C++ 忽略 NeedsRendering 标志。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中将 XFA 表单类型更改为标准 AcroForm。"
Abstract: "学习如何使用 Aspose.PDF for C++ 将 PDF 表单类型设置为标准。第二个示例在启用 IgnoreNeedsRendering 并保存转换后的文档之前检查 XFA 渲染标志。"
---

## 将动态 XFA 表单进行转换

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 获取 [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) 并将其类型设置为 [FormType](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/formtype/)::标准。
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

## 使用 XFA 渲染标志进行检查后进行转换

审查转换后的字段和外观，以确认您的输入，尤其是在忽略渲染要求时。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 获取 [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) 并确认其不为空。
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
