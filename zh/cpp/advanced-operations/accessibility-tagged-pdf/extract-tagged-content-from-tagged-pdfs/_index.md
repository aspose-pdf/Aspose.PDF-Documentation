---
title: "检查 C++ 中带有带标签的 PDF 内容"
linktitle: "提取带标签内容"
type: docs
weight: 20
url: /zh/cpp/extract-tagged-content-from-tagged-pdfs/
description: "在 C++ 中访问带标签的 PDF 内容，检查结构根节点和子元素，并更新可访问性元数据。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "检查 PDF 结构根节点并更新带标签的内容（C++）"
Abstract: "学习如何使用 Aspose.PDF for C++ 访问带标签的内容容器和逻辑结构根节点。检查子元素并更新其内容和可访问性元数据。"
---

使用 Aspose.PDF for C++ 访问带标签的内容容器，并检查 PDF 文档的逻辑结构。示例展示了元数据初始化、结构根节点访问、以及子元素的检查和修改。

## 获取带标签的内容容器

访问已标记的内容并定义文档元数据。

本示例创建一个新文档；它不会从现有 PDF 中提取文本。

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并使用 [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/) 获取其 [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)。
1. 使用 [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 和 [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 设置文档标题和语言。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存文档。

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void GetTaggedContent(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    taggedContent->SetTitle(u"Simple Tagged Pdf Document");
    taggedContent->SetLanguage(u"en-US");
    document->Save(outputFile);
}
```

## 访问结构根节点

获取结构树根节点和文档根元素。

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并使用 [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/) 获取其 [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)。
1. 使用 [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 和 [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 设置文档标题和语言。
1. 使用 [get_StructTreeRootElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 获取结构树根节点。
1. 使用 [get_RootElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 获取文档根节点。
1. 打印两个根节点的字符串表示形式。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存文档。

```cpp

#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/Element.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/ElementList.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructTreeRootElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void GetRootStructure(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    taggedContent->SetTitle(u"Tagged Pdf Document");
    taggedContent->SetLanguage(u"en-US");

    std::cout << "StructTreeRootElement: " << taggedContent->get_StructTreeRootElement()->ToString() << std::endl;
    std::cout << "RootElement: " << taggedContent->get_RootElement()->ToString() << std::endl;

    document->Save(outputFile);
}
```

## 检查并更新子元素

从现有结构树中读取可访问性属性，并更新嵌套元素。

该示例假定根节点在索引 1 处包含一个子元素。在对另一份文档应用相同索引之前，请先检查输入结构。

1. 将带标签的输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开，并获取其 [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)。
1. 使用 [get_ChildElements()](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/element/) 读取结构树根节点的子节点。
1. 将每个适用的子元素转换为 [StructureElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/structureelement/)，并打印其标题、语言、实际文本、扩展文本和替代文本。
1. 选择索引为 1 的根子元素，并遍历其子元素。
1. 更新每个适用子元素的元数据。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存文档。

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/Element.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/ElementList.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructTreeRootElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void AccessChildElements(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto taggedContent = document->get_TaggedContent();

    auto elementList = taggedContent->get_StructTreeRootElement()->get_ChildElements();
    for (const auto& element : elementList) {
        if (auto structureElement = System::ExplicitCast<StructureElement>(element)) {
            std::cout << "StructureElement properties - "
            << "title: " << structureElement->get_Title()
            << ", language: " << structureElement->get_Language()
            << ", actual_text: " << structureElement->get_ActualText()
            << ", expansion_text: " << structureElement->get_ExpansionText()
            << ", alternative_text: " << structureElement->get_AlternativeText() << std::endl;
        }
    }

    auto firstChild = taggedContent->get_RootElement()->get_ChildElements()->idx_get(1);
    for (const auto& element : firstChild->get_ChildElements()) {
        if (auto structureElement = System::ExplicitCast<StructureElement>(element)) {
            structureElement->set_Title(u"title");
            structureElement->set_Language(u"fr-FR");
            structureElement->set_ActualText(u"actual text");
            structureElement->set_ExpansionText(u"exp");
            structureElement->set_AlternativeText(u"alt");
        }
    }

    document->Save(outputFile);
}
```
