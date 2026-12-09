---
title: "用 C++ 提取 PDF 表单数据"
linktitle: "提取 AcroForm"
type: docs
weight: 30
url: /zh/cpp/extract-form/
description: "读取 PDF 表单字段值，并使用 Aspose.PDF for C++ 导出名为值的 JSON 对象。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "读取 AcroForm 值，并在 C++ 中导出字段数据为 JSON"
Abstract: "学习如何枚举字段名称并通过表单外观（Form facade）检索值 Aspose.PDF for C++。JSON 示例对字符串进行转义，而第二个入口点委托给相同的实现。"
---

读取 PDF 表单字段值，并使用 Aspose.PDF for C++ 导出名为值的 JSON 对象。

## 打印字段名称和值

outputFile 参数未被使用；结果将打印至控制台。

1. 为输入 PDF 创建一个 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 外观层。
1. 遍历 FieldNames。
1. 调用 [GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)（在 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 上），对每个名称执行一次，并打印其值。
1. 打印字段数量并关闭外观（facade）。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void GetValuesFromAllFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    for (const auto &name : form->get_FieldNames())
        std::cout << name << ": " << form->GetField(name) << std::endl;

    std::cout << "Fields: " << form->get_FieldNames()->get_Length() << std::endl;
    form->Close();
}
```

## 将字段值导出为 JSON 格式

此操作仅导出名称和值，不包含完整的字段定义、小部件几何布局或外观设置。

1. 为输入 PDF 创建一个 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 外观层。
1. 定义辅助函数，用于转义引号、反斜杠及控制字符。
1. 遍历 FieldNames，并在 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 上通过 [GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 获取每个字段的值。
1. 构建一个 JSON 对象，其属性将字段名称映射到字符串值。
1. 将 JSON 文本写入 outputFile 并关闭 Facade。

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFormFieldsToJson(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto escape = [](const String &value) {
        String result;
        for (int i = 0; i < value.get_Length(); ++i)
        {
            char16_t c = value[i];
            if (c == u'"' || c == u'\\')
            {
                result += u'\\';
                result += c;
            }
            else if (c < 0x20)
                result += String::Format(u"\\u{0:x4}", static_cast<int>(c));
            else
                result += c;
        }
        return result;
    };
    String json = u"{\n";
    auto names = form->get_FieldNames();
    for (int i = 0; i < names->get_Length(); ++i)
    {
        auto name = names->idx_get(i);
        json += u"    \"" + escape(name) + u"\": \"" + escape(form->GetField(name)) + u"\"";
        if (i + 1 < names->get_Length())
            json += u",";
        json += u"\n";
    }
    json += u"}\n";
    System::IO::File::WriteAllText(outputFile, json);
    form->Close();
}
```

## 使用委托 JSON 入口点

尽管带有 Doc 后缀，此包装器并未使用独立的基于文档的 JSON 序列化 API。

1. 保持 ExtractFormFieldsToJson()的声明和实现可用。
1. 使用输入 PDF 和输出 JSON 路径调用 ExtractFormFieldsToJsonDoc()。
1. 让其委托给前述的 JSON 导出器。

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFormFieldsToJsonDoc(String inputFile, String outputFile)
{
    ExtractFormFieldsToJson(inputFile, outputFile);
}
```
