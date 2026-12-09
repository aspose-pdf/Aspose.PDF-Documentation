---
title: "在 C++ 中处理 PDF 文件元数据"
linktitle: "PDF 文件元数据"
type: docs
weight: 200
url: /zh/cpp/pdf-file-metadata/
description: "读取和更新 PDF 文档信息，注册 XMP 命名空间前缀，并使用 Aspose.PDF for C++ 设置 XMP 值。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 C++ 获取和设置 PDF 文档属性和 XMP 元数据"
Abstract: "学习如何使用 Aspose.PDF for C++ 读取和更新作者、标题、关键词、日期及其他 PDF 信息字段。示例还注册了一个 XMP 命名空间前缀，并通过 XmpValue 添加时间戳和字符串值。"
---

本页面涵盖四个示例，用于读取文件信息、注册 XMP 命名空间前缀、更新标准属性和添加 XMP 值。

对于作者、标题、主题、关键词和日期等字段，请使用 [DocumentInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/documentinfo/)。对于 XMP 属性，请使用 [Metadata](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/)，并将 C++ 值用 [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/) 包裹。

配置项目以包含并链接 Aspose.PDF for C++，提供输入 PDF，并在调用示例前创建输出目录。代码片段省略了项目特定的 pdf-file-metadata.h 包含文件。读取函数会打印信息而不保存文件；每个写入函数接受其自身的输出路径。

## 获取 PDF 文件信息

读取标准文档信息并打印值，不修改 PDF。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 通过 get_Info() 访问其 [DocumentInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/documentinfo/)。
1. 读取作者、创建日期、关键词、修改日期、主题和标题。
1. 将值打印到控制台。

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocumentInfo.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: GetPdfFileInformation(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto docInfo = document->get_Info();

    std::cout << "Author: " << docInfo->get_Author() << std::endl;
    std::cout << "Creation Date: " << docInfo->get_CreationDate().ToString() << std::endl;
    std::cout << "Keywords: " << docInfo->get_Keywords() << std::endl;
    std::cout << "Modify Date: " << docInfo->get_ModDate().ToString() << std::endl;
    std::cout << "Subject: " << docInfo->get_Subject() << std::endl;
    std::cout << "Title: " << docInfo->get_Title() << std::endl;
}
```

## 设置带有命名空间前缀的 XMP 元数据

为 Adobe XMP 命名空间注册 xmp 前缀并添加修改时间戳。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 访问 [Metadata](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) 并使用 xmp 前缀和命名空间 URI 调用 [RegisterNamespaceUri()](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/)。
1. 获取当前 [DateTimeOffset](https://reference.aspose.com/pdf/cpp/system/datetimeoffset/) 并使用往返 o 格式进行格式化。
1. 将格式化的时间戳用 [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/) 包裹，并调用 [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) 用于 xmp:ModifyDate。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存更新后的 PDF。

```cpp
#include <iostream>
#include <system/date_time_offset.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Metadata.h>
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: SetPrefixMetadata(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Metadata()->RegisterNamespaceUri(u"xmp", u"http://ns.adobe.com/xap/1.0/");
    document->get_Metadata()->Add(u"xmp:ModifyDate", MakeObject<XmpValue>(DateTimeOffset::get_Now().ToString(u"o")));
    document->Save(outputFile);

    std::cout << "Prefix metadata saved to " << outputFile << std::endl;
}
```

## 设置 PDF 文件信息

更新文档信息字段并保存一个单独的输出 PDF。

示例将当前时间同时赋值给 CreationDate 和 ModDate，替换任何现有的创建日期。如果您需要保留原始日期，请调整这些赋值。

1. 将输入 PDF 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 方式打开，并访问其 [DocumentInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/documentinfo/)。
1. 使用 [DateTime::get_Now()](https://reference.aspose.com/pdf/cpp/system/datetime/) 获取当前时间。
1. 设置 Author、CreationDate、Keywords、ModDate、Subject 和 Title。
1. 设置 Producer 和 Creator。
1. 保存 PDF 并与 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 一起打印输出路径。

```cpp
#include <iostream>
#include <system/date_time.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocumentInfo.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: SetFileInformation(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto docInfo = document->get_Info();
    auto now = DateTime::get_Now();

    docInfo->set_Author(u"Aspose");
    docInfo->set_CreationDate(now);
    docInfo->set_Keywords(u"Aspose.Pdf, DOM, API");
    docInfo->set_ModDate(now);
    docInfo->set_Subject(u"PDF Information");
    docInfo->set_Title(u"Setting PDF Document Information");
    docInfo->set_Producer(u"Custom producer");
    docInfo->set_Creator(u"Custom creator");
    document->Save(outputFile);

    std::cout << "File information saved to " << outputFile << std::endl;
}
```

## 设置 XMP 属性值

将样本创建日期、昵称和自定义属性添加到 PDF 元数据中。

该示例保留提供的 xmp:CustomProperty 名称，将其视为样本应用程序数据，而非标准 XMP 属性。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 通过 get_Metadata() 访问 [Metadata](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/)。
1. 将当前 [DateTimeOffset](https://reference.aspose.com/pdf/cpp/system/datetimeoffset/) 四舍五入字符串包装在 [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/) 中，并添加 xmp:CreateDate。
1. 使用 [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/) 字符串添加 xmp:Nickname 和 xmp:CustomProperty。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存更新后的 PDF，并打印输出路径。

```cpp
#include <iostream>
#include <system/date_time_offset.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Metadata.h>
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: SetXmpMetadata(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Metadata()->Add(u"xmp:CreateDate", MakeObject<XmpValue>(DateTimeOffset::get_Now().ToString(u"o")));
    document->get_Metadata()->Add(u"xmp:Nickname", MakeObject<XmpValue>(u"Nickname"));
    document->get_Metadata()->Add(u"xmp:CustomProperty", MakeObject<XmpValue>(u"Custom Value"));
    document->Save(outputFile);

    std::cout << "XMP metadata saved to " << outputFile << std::endl;
}
```
