---
title: "用 C++ 填充 PDF 表单字段"
linktitle: "填充 AcroForm"
type: docs
weight: 20
url: /zh/cpp/fill-form/
description: "使用 Aspose.PDF for C++ 在现有 PDF 表单中填充选定的命名字段。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 C++ 填充命名的 AcroForm 字段"
Abstract: "学习如何匹配现有字段名称，并使用 Aspose.PDF for C++ 中的表单外观分配值。示例填充四个选定字段并保存更新的 PDF。"
---

## 填充选定的命名字段

仅填充匹配的字段名称。示例不检查 FillField() 的布尔结果。

1. 为输入 PDF 创建一个 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 外观层。
1. 为“名”、“姓”、“城市”和“国家”准备提供的名称和值。
1. 遍历 FieldNames 并匹配四个目标名称。
1. 对匹配的字段调用 [FillField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 作用于 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)。
1. 将 facade 保存到 outputFile 并关闭它。

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void FillForm(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    const String names[] = {u"First Name", u"Last Name", u"City", u"Country"};
    const String values[] = {u"Alexander_New", u"Greenfield_New", u"Yellowtown_New", u"Redland_New"};
    for (const auto &fieldName : form->get_FieldNames())
        for (int i = 0; i < 4; ++i)
            if (fieldName == names[i])
                form->FillField(fieldName, values[i]);
    form->Save(outputFile);
    form->Close();
}
```
