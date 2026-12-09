---
title: "使用 C++ 提取 AcroForm 数据"
linktitle: "从 AcroForm 中提取数据"
type: docs
weight: 50
url: /zh/cpp/extract-data-from-acroform/
description: "读取 PDF 表单字段并将值导出到 XML、FDF、XFDF 或使用 Aspose.PDF for C++ 导出为 JSON 格式文件。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 C++ 读取并导出 PDF 表单字段值"
Abstract: "学习如何使用 Aspose.PDF for C++ 读取 AcroForm 字段名称和值。示例将表单数据导出到 XML、FDF 和 XFDF，并将字段值写入 JSON 格式文件。"
---

读取 PDF 表单字段并将值导出到 XML、FDF、XFDF 或使用 Aspose.PDF for C++ 导出为 JSON 格式文件。

## 读取字段名称和值

打印每个表单字段的部分名称和值。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 获取文档表单字段。
1. 遍历字段并读取 PartialName 和 Value。
1. 打印每个名称和值。

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFormFields(System::String inputFile)
{
    // Open document
    auto document = MakeObject<Document>(inputFile);

    // Get values from all fields
    for (auto& formField : document->get_Form()->get_Fields()) {
        System::Console::WriteLine(u"Field Name : {0}", formField->get_PartialName());
        System::Console::WriteLine(u"Value : {0}", formField->get_Value());
    }
}
```

## 将表单数据导出到 XML

将表单数据写入 XML 输出流。

1. 从输入文件创建 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 门面。
1. 打开一个可写输出流。
1. 使用流调用 [ExportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)。
1. 关闭输出流。

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Facades/Form.h>

void ExtractFormFieldsToXML(System::String inputFile, System::String outputFile)
{

    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto fdfOutputStream = System::IO::File::OpenWrite(outputFile);

    // Export data
    form->ExportXml(fdfOutputStream);

    // Close file stream
    fdfOutputStream->Close();
}
```

## 将表单数据导出到 FDF

将表单数据写入一个 FDF 输出流。

1. 从输入文件创建 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 门面。
1. 打开一个可写输出流。
1. 使用流调用 [ExportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)。
1. 关闭输出流。

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Facades/Form.h>

void ExtractFormExportFDF(System::String inputFile, System::String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);

    auto fdfOutputStream = System::IO::File::OpenWrite(outputFile);

    // Export data
    form->ExportFdf(fdfOutputStream);

    // Close file stream
    fdfOutputStream->Close();
}
```

## 将表单数据导出到 XFDF

将表单数据写入 XFDF 输出流。

1. 从输入文件创建 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 门面。
1. 打开一个可写输出流。
1. 使用流调用 [ExportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)。
1. 关闭输出流。

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Facades/Form.h>

void ExtractFormExportXFDF(System::String inputFile, System::String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);

    auto fdfOutputStream = System::IO::File::OpenWrite(outputFile);

    // Export data
    form->ExportXfdf(fdfOutputStream);

    // Close file stream
    fdfOutputStream->Close();
}
```

## 导出字段值到 JSON 格式的文件

构建一个将字段名映射到值的对象，并将其写在输入 PDF 旁边。

辅助函数仅转义反斜杠和引号。包含换行等控制字符的值需要额外的 JSON 转义。示例会覆盖派生的 JSON 输出路径。

1. 从输入文件创建 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 门面。
1. 读取 FieldNames 并使用 [GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 获取每个值。
1. 使用提供的辅助程序转义反斜杠和引号。
1. 使用 StringBuilder 构建对象文本。
1. 将文本保存到 inputFile + .json。

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/Form.h>

using namespace System;
using namespace Aspose::Pdf::Facades;

static String escapeJson(String value) {
    if (value == nullptr) {
        return String::Empty;
    }
    return value
        .Replace(u"\\", u"\\\\")
        .Replace(u"\"", u"\\\"");
}

void ExtractFormFieldsToJSON(System::String inputFile)
{
    auto form = MakeObject<Form>(inputFile);

    auto json = MakeObject<System::Text::StringBuilder>();
    json->Append(u"{\n");
    auto fieldNames = form->get_FieldNames();
    for (int i = 0; i < fieldNames->get_Length(); i++) {
        String fieldName = fieldNames[i];
        json->Append(u"    \"")
            ->Append(escapeJson(fieldName))
            ->Append(u"\": \"")
            ->Append(escapeJson(form->GetField(fieldName)))
            ->Append(u"\"");
        if (i < fieldNames->get_Length() - 1) {
            json->Append(u",");
        }
        json->Append(u"\n");
    }
    json->Append(u"}\n");
    System::IO::File::WriteAllText(inputFile + u".json", json->ToString());
}
```
