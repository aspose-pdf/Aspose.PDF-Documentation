---
title: 在 C++ 中提取 PDF 表单数据
linktitle: 提取 AcroForm
type: docs
weight: 30
url: /zh/cpp/extract-form/
description: 使用 Aspose.PDF for C++ 读取 PDF 表单字段值并导出名称到值的 JSON 对象。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中读取 AcroForm 值并将字段数据导出为 JSON
Abstract: 学习如何通过 Aspose.PDF for C++ 中的 Form 外观枚举字段名称并检索值。JSON 示例对字符串进行转义，而第二个入口点委托给同一实现。
---

使用 Aspose.PDF for C++ 读取 PDF 表单字段值并导出名称到值的 JSON 对象，适用于 C++。

## 打印字段名称和值

outputFile 参数未使用；结果打印到控制台。

1. 为输入的 PDF 创建一个 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 外观。
1. 遍历 FieldNames。
1. 对每个名称，在 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 上调用 [GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 并打印其值。
1. 打印字段计数并关闭外观。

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

## 将字段值导出为 JSON

这将导出名称和值，而不是完整的字段定义、控件几何或外观设置。

1. 为输入的 PDF 创建一个 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 门面。
1. 定义转义引号、反斜杠和控制字符的辅助函数。
1. 遍历 FieldNames 并使用 [GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 在 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 上检索每个值。
1. 构建一个 JSON 对象，其属性将字段名称映射到字符串值。
1. 将 JSON 文本写入 outputFile 并关闭 facade。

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

## 使用委托的 JSON 入口点

尽管带有 Doc 后缀，这个包装器并未使用单独的基于 Document 的 JSON 序列化 API。

1. 保持 ExtractFormFieldsToJson() 的声明和实现可用。
1. 使用输入的 PDF 和输出的 JSON 路径调用 ExtractFormFieldsToJsonDoc()。
1. 让它委托给前面的 JSON 导出器。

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
