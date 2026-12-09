---
title: "在 C++ 中导入和导出 PDF 表单数据"
linktitle: "导入和导出表单数据"
type: docs
weight: 40
url: /zh/cpp/import-export-form-data/
description: "使用 Aspose.PDF for C++，以 FDF、XFDF 和 XML 格式导出和导入 PDF 表单数据。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中通过 FDF、XFDF 和 XML 交换 AcroForm 数据。"
Abstract: "学习如何使用 Aspose.PDF for C++ 在 PDF 和外部数据文件之间移动字段数据。示例导出三种格式，并在保存更新的 PDF 前导入匹配的数据文件。"
---

## 将表单数据导出到 FDF

1. 为输入 PDF 创建一个 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 外观层。
1. 创建一个可写输出流。
1. 使用流调用 [ExportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 上的 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)。
1. 关闭流和外观。

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>

using namespace System;

void ExportDataToFdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::Create(outputFile);
    form->ExportFdf(stream);
    stream->Close();
    form->Close();
}
```

## 将表单数据导出到 XFDF

1. 为输入 PDF 创建一个 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 外观层。
1. 创建一个可写输出流。
1. 使用流调用 [ExportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 上的 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)。
1. 关闭流和外观。

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExportDataToXfdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::Create(outputFile);
    form->ExportXfdf(stream);
    stream->Close();
    form->Close();
}
```

## 将表单数据导出到 XML

1. 为输入 PDF 创建一个 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 外观层。
1. 创建一个可写输出流。
1. 使用流调用 [ExportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 上的 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)。
1. 关闭流和外观。

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExportDataToXml(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::Create(outputFile);
    form->ExportXml(stream);
    stream->Close();
    form->Close();
}
```

## 从 FDF 导入表单数据

数据文件相对于 outputFile 解析，而不是 inputFile。

1. 为输入 PDF 创建一个 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 外观层。
1. 从输出 PDF 目录打开 StudentInfoFormElectronic.fdf。
1. 使用流调用 [ImportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 上的 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)。
1. 将修改后的 PDF 保存到 outputFile。
1. 关闭输入流和外观界面。

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ImportDataFromFdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::OpenRead(System::IO::Path::Combine(
        System::IO::Path::GetDirectoryName(outputFile), u"StudentInfoFormElectronic.fdf"));
    form->ImportFdf(stream);
    form->Save(outputFile);
    stream->Close();
    form->Close();
}
```

## 从 XFDF 导入表单数据

数据文件相对于 outputFile 解析，而不是 inputFile。

1. 为输入 PDF 创建一个 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 外观层。
1. 从输出 PDF 目录打开 StudentInfoFormElectronic.xfdf。
1. 使用流调用 [ImportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 上的 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)。
1. 将修改后的 PDF 保存到 outputFile。
1. 关闭输入流和外观界面。

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ImportDataFromXfdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::OpenRead(System::IO::Path::Combine(
        System::IO::Path::GetDirectoryName(outputFile), u"StudentInfoFormElectronic.xfdf"));
    form->ImportXfdf(stream);
    form->Save(outputFile);
    stream->Close();
    form->Close();
}
```

## 从 XML 导入表单数据

XML 示例在成功后关闭流和外观界面，当捕获到 System::Exception 时，再重新抛出异常。

1. 为输入 PDF 创建一个 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 外观层。
1. 从输出 PDF 目录打开 StudentInfoFormElectronic.xml。
1. 使用流调用 [ImportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 上的 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)。
1. 将修改后的 PDF 保存到 outputFile。
1. 关闭输入流和外观界面。

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ImportDataFromXml(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::OpenRead(System::IO::Path::Combine(
        System::IO::Path::GetDirectoryName(outputFile), u"StudentInfoFormElectronic.xml"));

    const auto cleanup = [&]() {
        stream->Close();
        form->Close();
    };

    try {
        form->ImportXml(stream);
        form->Save(outputFile);
    }
    catch (const System::Exception&) {
        cleanup();
        throw;
    }

    cleanup();
}
```
