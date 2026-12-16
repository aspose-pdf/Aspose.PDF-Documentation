---
title: "使用 C++ 向 PDF 添加附件"
linktitle: "向 PDF 添加附件"
type: docs
weight: 10
url: /zh/cpp/add-attachment-to-pdf-document/
description: "使用 Aspose.PDF for C++ 在现有 PDF 中嵌入 Word 文档，并将其文件名作为集合键。"
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 C++ 将 Word 文档附加到 PDF"
Abstract: "创建一个包含路径和描述的文件规范。将其添加到嵌入文件集合中，并保存更新后的 PDF。"
---

要将文件附加到 PDF，请将其添加到文档的嵌入文件集合中。将 `inputFile` 设为原始 PDF 的路径，将 `outputFile` 设为新 PDF 的路径。

以下示例将 `sample_word.docx` 附加到现有的 PDF。将 Word 文档放置在与输入的 PDF 相同的目录中。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开 `inputFile`。
1. 使用 [Path::GetDirectoryName()](https://reference.aspose.com/pdf/cpp/system.io/path/getdirectoryname/) 来查找输入 PDF 的目录。使用 [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) 将 `sample_word.docx` 追加到目录路径。
1. 使用 Word 文档的路径和描述创建一个 [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/)。
1. 使用 [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) 检索 [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/)。调用 [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/add/)，将由 [Path::GetFileName()](https://reference.aspose.com/pdf/cpp/system.io/path/getfilename/) 返回的名称作为键，文件规范作为值。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 将更新后的 PDF 保存到 `outputFile`。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void Add(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto attachment = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample_word.docx");
    auto file = MakeObject<FileSpecification>(attachment, u"Sample text file");
    document->get_EmbeddedFiles()->Add(System::IO::Path::GetFileName(attachment), file);
    document->Save(outputFile);
}
```

## 附件相关主题

- [管理 PDF 附件](/pdf/zh/cpp/attachments/)
- [从 PDF 提取附件](/pdf/zh/cpp/extract-attachment/)
- [从 PDF 删除附件](/pdf/zh/cpp/removing-attachment-from-an-existing-pdf/)
- [创建和管理 PDF 文件包](/pdf/zh/cpp/portfolio/)
