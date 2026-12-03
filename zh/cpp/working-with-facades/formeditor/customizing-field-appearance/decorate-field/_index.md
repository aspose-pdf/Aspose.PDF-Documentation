---
title: 在 C++ 中装饰字段
linktitle: 装饰字段
type: docs
weight: 10
url: /zh/cpp/decorate-field/
description: 在 C++ 中使用 Aspose.PDF 的 FormEditor facade 装饰字段。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 FormEditor Facade 装饰字段
Abstract: 将红色背景、蓝色文字、绿色边框和居中对齐应用于 First Name。
---

使用 [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) 完成此任务。下面的示例保留原始 C++ 代码和 API 参考步骤。

## 装饰字段

将红色背景、蓝色文字、绿色边框和居中对齐应用于 First Name。

1. 使用 [FormFieldFacade](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formfieldfacade/) 配置字段颜色和对齐方式。
1. 创建 [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)。
1. 使用 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) 绑定 PDF 输入。
1. 使用示例值通过 [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) 设置外观。
1. 使用 [FormEditor::DecorateField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/decoratefield/) 应用已配置的外观。
1. 使用 [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/) 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <Aspose.PDF.Cpp/Facades/FormFieldFacade.h>
#include <drawing/color.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using DrawingColor = System::Drawing::Color;

void DecorateField(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    auto facade = MakeObject<FormFieldFacade>();
    facade->set_BackgroundColor(DrawingColor::get_Red());
    facade->set_TextColor(DrawingColor::get_Blue());
    facade->set_BorderColor(DrawingColor::get_Green());
    facade->set_Alignment(FormFieldFacade::AlignCenter);
    editor->set_Facade(facade);
    editor->DecorateField(u"First Name");
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
