---
title: "使用 C++ 从 PDF 提取附件"
linktitle: "从 PDF 提取附件"
type: docs
weight: 50
url: /zh/cpp/extract-attachment/
description: "使用 C++ 按名称提取嵌入文件、检查文件元数据并从 PDF 文件附件注释中保存文件。"
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 C++ 保存 PDF 附件并读取文件元数据"
Abstract: "在嵌入文件集合中搜索特定文件，或将所有文件保存到目录。另一个示例检索第 1 页上的第一个文件附件。"
---

使用 [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) 检索文档附件。对于附加到页面的文件，读取该页面的注释。

将 `inputFile` 设为输入 PDF 的路径。为 `outputFile` 指定可写的文件路径，为 `outputDir` 指定现有目录。如果两个输出文件同名，后保存的文件可能会覆盖先保存的文件。

## 按名称提取附件

此示例将名为 `rfc822.txt` 的第一个附件保存到 `outputFile`。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开 `inputFile`。
1. 遍历由 [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) 返回的文件规范。
1. 对每个条目，将 [FileSpecification::get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/) 与 `rfc822.txt` 进行比较。
1. 首次匹配到指定名称时，使用 [File::Create()](https://reference.aspose.com/pdf/cpp/system.io/file/create/) 创建 `outputFile`，再使用 [CopyTo()](https://reference.aspose.com/pdf/cpp/system.io/stream/copyto/) 将 [get_Contents()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_contents/) 返回的流的内容复制到该文件中。
1. 在输出流上调用 [Close()](https://reference.aspose.com/pdf/cpp/system.io/stream/close/) 并返回。如果没有名称匹配，则抛出 `std::runtime_error`。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <stdexcept>

using namespace System;
using namespace Aspose::Pdf;

void ExtractSingle(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& file : document->get_EmbeddedFiles()) {
        if (file->get_Name() == u"rfc822.txt") {
            auto output = System::IO::File::Create(outputFile);
            file->get_Contents()->CopyTo(output);
            output->Close();
            return;
        }
    }
    throw std::runtime_error("Attachment 'rfc822.txt' not found in PDF");
}
```

## 提取所有附件并显示元数据

以下示例将每个嵌入文件保存到 `outputDir`，并将其元数据打印到控制台。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开 `inputFile`。
1. 调用 [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) 并处理集合中的每个 [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/)。
1. 使用 [get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/) 读取名称。如果它为空，尝试 [get_UnicodeName()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_unicodename/)。如果两者都为空，则生成类似 `attachment_1.bin` 的名称。
1. 打印选定的名称，以及来自 [get_Description()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_description/) 的描述和来自 [get_MIMEType()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_mimetype/) 的 MIME 类型。
1. 如果 [get_Params()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_params/) 返回一个 [FileParams](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/) 对象，则使用 [get_CreationDate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/get_creationdate/)、[get_ModDate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/get_moddate/) 和 [get_Size()](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/get_size/) 打印创建日期、修改日期和大小。
1. 使用 [Path::GetFileName()](https://reference.aspose.com/pdf/cpp/system.io/path/getfilename/) 提取不含目录路径的文件名。如果名称为空或为 `.` 或 `..`，则生成新名称。然后使用 [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) 构建文件在 `outputDir` 中的路径。
1. 使用 [File::Create()](https://reference.aspose.com/pdf/cpp/system.io/file/create/) 创建输出文件。使用 [CopyTo()](https://reference.aspose.com/pdf/cpp/system.io/stream/copyto/) 将 [get_Contents()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_contents/) 返回的流复制到文件中，然后在输出流上调用 [Close()](https://reference.aspose.com/pdf/cpp/system.io/stream/close/)。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <Aspose.PDF.Cpp/FileParams.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;

void ExtractAll(String inputFile, String outputDir)
{
    auto document = MakeObject<Document>(inputFile);
    int index = 1;
    for (auto& file : document->get_EmbeddedFiles()) {
        auto name = file->get_Name();
        if (String::IsNullOrWhiteSpace(name)) name = file->get_UnicodeName();
        if (String::IsNullOrWhiteSpace(name)) name = String::Format(u"attachment_{0}.bin", index);
        std::cout
            << "Name: " << name << std::endl
            << "Description: " << file->get_Description() << std::endl
            << "Mime Type: " << file->get_MIMEType() << std::endl;
        if (auto params = file->get_Params()) {
            std::cout << "Creation Date: " << params->get_CreationDate()
                << "\nModification Date: " << params->get_ModDate()
                << "\nSize: " << params->get_Size() << std::endl;
        }
        // Keep embedded paths within the selected output directory.
        name = System::IO::Path::GetFileName(name);
        if (name == u"." || name == u".." || String::IsNullOrWhiteSpace(name))
            name = String::Format(u"attachment_{0}.bin", index);
        auto output = System::IO::File::Create(System::IO::Path::Combine(outputDir, name));
        file->get_Contents()->CopyTo(output);
        output->Close();
        ++index;
    }
}
```

## 从文件附件注释中提取文件

[FileAttachmentAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/fileattachmentannotation/) 将文件与 PDF 页面上的位置关联。要检索该文件，请读取该页面上的注释。

此示例仅检查第 1 页。如果页面上有多种类型的注释，请在调用 `ExplicitCast` 之前检查每个注释的类型。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开 `inputFile`。
1. 使用 [get_Pages()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_pages/) 访问页面，并使用 [PageCollection::idx_get(1)](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/idx_get/) 选择第 1 页。
1. 调用 [Page::get_Annotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) 并遍历 [AnnotationCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/)。
1. 使用 `ExplicitCast` 将注释转换为 [FileAttachmentAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/fileattachmentannotation/) 类型。如果结果为 null，则继续处理下一个注释。
1. 调用 [get_File()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/fileattachmentannotation/get_file/) 获取 [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) 对象。将 [get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/) 的返回值传给 [Path::GetFileName()](https://reference.aspose.com/pdf/cpp/system.io/path/getfilename/)，提取不含目录路径的文件名。
1. 在名称前添加 `extracted-`，并使用 [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) 在 `outputDir` 中构建路径。
1. 使用 [File::Create()](https://reference.aspose.com/pdf/cpp/system.io/file/create/) 创建输出文件。使用 [CopyTo()](https://reference.aspose.com/pdf/cpp/system.io/stream/copyto/) 将 [get_Contents()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_contents/) 返回的流复制到文件，然后在输出流上调用 [Close()](https://reference.aspose.com/pdf/cpp/system.io/stream/close/)。
1. 在保存第一个文件后返回。如果循环结束时未保存任何文件，则打印一条消息。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/FileAttachmentAnnotation.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void ExtractAnnotation(String inputFile, String outputDir)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        auto attachment = ExplicitCast<FileAttachmentAnnotation>(annotation);
        if (!attachment) continue;
        auto file = attachment->get_File();
        auto name = u"extracted-" + System::IO::Path::GetFileName(file->get_Name());
        auto output = System::IO::File::Create(System::IO::Path::Combine(outputDir, name));
        file->get_Contents()->CopyTo(output);
        output->Close();
        return;
    }
    std::cout << "File attachment annotation not found." << std::endl;
}
```

## 附件相关主题

- [管理 PDF 附件](/pdf/zh/cpp/attachments/)
- [向 PDF 添加附件](/pdf/zh/cpp/add-attachment-to-pdf-document/)
- [从 PDF 删除附件](/pdf/zh/cpp/removing-attachment-from-an-existing-pdf/)
- [创建和管理 PDF 文件包](/pdf/zh/cpp/portfolio/)
