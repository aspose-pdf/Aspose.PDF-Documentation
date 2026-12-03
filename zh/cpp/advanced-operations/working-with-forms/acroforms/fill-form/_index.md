---
title: 在 C++ 中填充 PDF 表单字段
linktitle: 填充 AcroForm
type: docs
weight: 20
url: /zh/cpp/fill-form/
description: 使用 Aspose.PDF for C++ 填充现有 PDF 表单中选定的具名字段。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 C++ 填充具名 AcroForm 字段
Abstract: 了解如何使用 Aspose.PDF for C++ 中的 Form facade 匹配现有字段名称并分配值。示例填充了四个选定的字段并保存了更新后的 PDF。
---

## 填充选定的具名字段

仅填充匹配的字段名称。示例未检查 FillField() 的布尔结果。

1. 为输入 PDF 创建一个 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 门面。
1. 准备提供的名称和值，用于名、姓、城市和国家。
1. 遍历 FieldNames 并匹配这四个目标名称。
1. 对匹配的字段，在 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 上调用 [FillField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)。
1. 将门面保存到 outputFile 并关闭。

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
