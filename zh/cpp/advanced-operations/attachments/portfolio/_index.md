---
title: "使用 C++ 创建和管理 PDF 文件包"
linktitle: "创建和管理 PDF 文件包"
type: docs
weight: 20
url: /zh/cpp/portfolio/
description: "从 Excel、Word 和 PNG 文件创建一个 PDF 文件包，或在 C++ 中删除现有文件包中的所有文件。"
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 C++ 将多个文件放入同一个 PDF 文件包"
Abstract: "创建一个集合，为每个源文件添加带有描述的文件规范。了解如何删除现有文件包中的所有文件并保存结果。"
---

PDF 文件包将多个相关文件存放在一个 PDF 中，并保留各文件的原始格式。使用 [Aspose.PDF for C++](https://reference.aspose.com/pdf/cpp/) 可以创建 PDF 文件包或移除其中的文件。

## 创建 PDF 文件包

在运行此示例之前，将 `sample_excel.xlsx`、`sample_word.docx` 和 `sample_image.png` 放入 `inputDir` 中。

1. 创建一个空的 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 创建一个 [Collection](https://reference.aspose.com/pdf/cpp/aspose.pdf/collection/)，并使用 [set_Collection()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/set_collection/) 将其分配给文档。
1. 对于每个文件名，使用 [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) 在 `inputDir` 中构建路径，并从该路径创建一个 [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/)。
1. 使用 [set_Description()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/set_description/) 设置相应的描述。
1. 使用 [get_Collection()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_collection/) 检索文件包，并调用 [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/add/) 添加文件规范。
1. 在添加所有三个文件后，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 将文件包保存到 `outputFile`。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Collection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void CreatePortfolio(String inputDir, String outputFile)
{
    auto document = MakeObject<Document>();
    document->set_Collection(MakeObject<Collection>());
    const char16_t* names[] = {u"sample_excel.xlsx", u"sample_word.docx", u"sample_image.png"};
    const char16_t* descriptions[] = {u"Excel File", u"Word File", u"Image File"};
    for (int index = 0; index < 3; ++index) {
        auto file = MakeObject<FileSpecification>(System::IO::Path::Combine(inputDir, names[index]));
        file->set_Description(descriptions[index]);
        document->get_Collection()->Add(file);
    }
    document->Save(outputFile);
}
```

## 删除 PDF 文件包中的所有文件

使用上一个示例中创建的文件包，或将另一个 PDF 文件包作为 `inputFile` 传递。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开文件包。
1. 调用 [get_Collection()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_collection/) 检索文件包的 [Collection](https://reference.aspose.com/pdf/cpp/aspose.pdf/collection/)。
1. 调用不带参数的 [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/delete/)，删除文件包中的所有文件。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 将更新后的 PDF 保存到 `outputFile`。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Collection.h>

void RemovePortfolioFiles(System::String inputFile, System::String outputFile)
{
    auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
    document->get_Collection()->Delete();
    document->Save(outputFile);
}
```

## 附件相关主题

- [管理 PDF 附件](/pdf/zh/cpp/attachments/)
- [向 PDF 添加附件](/pdf/zh/cpp/add-attachment-to-pdf-document/)
- [从 PDF 提取附件](/pdf/zh/cpp/extract-attachment/)
- [从 PDF 删除附件](/pdf/zh/cpp/removing-attachment-from-an-existing-pdf/)
