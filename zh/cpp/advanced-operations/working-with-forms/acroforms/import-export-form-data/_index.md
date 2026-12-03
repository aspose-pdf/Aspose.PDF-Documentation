---
title: 在 C++ 中导入和导出 PDF 表单数据
linktitle: 导入和导出表单数据
type: docs
weight: 40
url: /zh/cpp/import-export-form-data/
description: 使用 Aspose.PDF for C++ 导出和导入 PDF 表单数据，支持 FDF、XFDF 和 XML 格式。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中通过 FDF、XFDF 和 XML 交换 AcroForm 数据
Abstract: 学习如何使用 Aspose.PDF for C++ 在 PDF 与外部数据文件之间移动字段数据。示例导出三种格式并在保存更新后的 PDF 之前导入匹配的数据文件。
---

## 将表单数据导出为 FDF

1. 为输入 PDF 创建一个 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) facade。
1. 创建一个可写的输出流。
1. 使用流在 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 上调用 [ExportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)。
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

## 将表单数据导出为 XFDF

1. 为输入 PDF 创建一个 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 外观。
1. 创建一个可写的输出流。
1. 在 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 上调用 [ExportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)，使用流。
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

## 导出表单数据为 XML

1. 为输入 PDF 创建一个 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 门面。
1. 创建一个可写的输出流。
1. 在 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 上调用 [ExportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)，使用流。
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

数据文件是相对于 outputFile 解析的，而不是相对于 inputFile。

1. 为输入 PDF 创建一个 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 外观。
1. 从输出 PDF 目录打开 StudentInfoFormElectronic.fdf。
1. 在 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 上调用 [ImportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 并使用流。
1. 将修改后的 PDF 保存到 outputFile。
1. 关闭输入流和外观。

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

数据文件是相对于 outputFile 解析的，而不是相对于 inputFile。

1. 为输入 PDF 创建一个 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) facade。
1. 从输出 PDF 目录中打开 StudentInfoFormElectronic.xfdf。
1. 在 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 上调用 [ImportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)，并使用流。
1. 将修改后的 PDF 保存到 outputFile。
1. 关闭输入流和外观。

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

XML 示例在成功后关闭流和外观，并在捕获到 System::Exception 时重新抛出该异常。

1. 为输入 PDF 创建一个 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 外观。
1. 打开输出 PDF 目录中的 StudentInfoFormElectronic.xml。
1. 在 [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 上调用 [ImportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)，使用流。
1. 将修改后的 PDF 保存到 outputFile。
1. 关闭输入流和外观。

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
