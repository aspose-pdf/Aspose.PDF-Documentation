---
title: "使用 C++ 从 PDF 删除附件"
linktitle: "从 PDF 删除附件"
type: docs
weight: 30
url: /zh/cpp/removing-attachment-from-an-existing-pdf/
description: "通过其集合键删除一个嵌入文件，或使用 Aspose.PDF for C++ 从 PDF 中删除所有嵌入文件。"
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 C++ 从 PDF 中删除一个或全部嵌入文件"
Abstract: "使用 DeleteByKey 根据集合键删除指定的嵌入文件。要清空集合，请调用不带参数的 Delete，然后保存 PDF。"
---

将 `inputFile` 设为原始 PDF 的路径，并为 `outputFile` 指定另一条路径，以保留原始 PDF。

## 根据集合键删除单个附件

使用添加文件时指定的键。该键可能与 [FileSpecification::get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/) 返回的文件名不同。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开 `inputFile`。
1. 调用 [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) 以访问文档的 [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/)。
1. 将 `rfc822.txt` 传递给 [DeleteByKey()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/deletebykey/) 以删除具有该键的条目。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 将更新后的 PDF 保存到 `outputFile`。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>

void RemoveSingle(System::String inputFile, System::String outputFile)
{
    auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
    document->get_EmbeddedFiles()->DeleteByKey(u"rfc822.txt");
    document->Save(outputFile);
}
```

## 删除所有嵌入文件

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开 `inputFile`。
1. 调用 [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) 以访问文档的 [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/)。
1. 调用 [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/delete/)（不带参数）以删除集合中的所有条目。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 将更新的 PDF 保存到 `outputFile`。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>

void RemoveAll(System::String inputFile, System::String outputFile)
{
    auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
    document->get_EmbeddedFiles()->Delete();
    document->Save(outputFile);
}
```

## 附件相关主题

- [管理 PDF 附件](/pdf/zh/cpp/attachments/)
- [向 PDF 添加附件](/pdf/zh/cpp/add-attachment-to-pdf-document/)
- [从 PDF 提取附件](/pdf/zh/cpp/extract-attachment/)
- [创建和管理 PDF 文件包](/pdf/zh/cpp/portfolio/)
