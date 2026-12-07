---
title: 在 C++ 中获取、更新并展开 PDF 书签
linktitle: 获取、更新并展开书签
type: docs
weight: 20
url: /zh/cpp/get-update-and-expand-bookmark/
description: 读取书签标题、样式和页码，更新子书签，并使用 Aspose.PDF for C++ 展开顶级大纲。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 检查 PDF 大纲目标并在 C++ 中更新书签显示
Abstract: 使用 Aspose.PDF for C++ 读取书签属性和目标页码。示例还会更新第一个子书签，并将文档配置为显示展开的顶层大纲。
---

使用这些示例检查大纲属性或更改现有书签。更新示例需要一个包含至少一个子项的顶层条目。

在运行保存文件的示例之前，配置 C++ SDK 的 Aspose.PDF for C++ 并创建输出目录。代码片段保留源包含、函数参数、坐标和操作设置，省略项目运行器头部。

## 读取顶层书签

打印每个顶层书签的标题、斜体标志、粗体标志和颜色。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 遍历基于 1 的 [OutlineCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/) 索引。
1. 读取并打印 [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) 的标题和样式属性。

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetBookmarks(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 1; i <= document->get_Outlines()->get_Count(); i++) {
        auto outlineItem = document->get_Outlines()->idx_get(i);
        std::cout << outlineItem->get_Title() << std::endl;
        std::cout << outlineItem->get_Italic() << std::endl;
        std::cout << outlineItem->get_Bold() << std::endl;
        std::cout << outlineItem->get_Color().ToString() << std::endl;
    }
}
```

## 读取子书签

打印顶层书签属性以及其直接子项的相同属性。该示例不会递归到更深的层级。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 遍历文档 [Outlines](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_outlines/)。
1. 读取每个 [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) 并打印其标题和样式。
1. 枚举该项目的直接子项并打印它们的属性。

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/Bookmarks.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetChildBookmarks(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 1; i <= document->get_Outlines()->get_Count(); i++) {
        auto outlineItem = document->get_Outlines()->idx_get(i);
        std::cout << outlineItem->get_Title() << std::endl;
        std::cout << outlineItem->get_Italic() << std::endl;
        std::cout << outlineItem->get_Bold() << std::endl;
        std::cout << outlineItem->get_Color().ToString() << std::endl;
        int count = outlineItem->get_Count();
        if (count > 0) {
            std::cout << "Child Bookmarks" << std::endl;
            for (int j = 1; j <= outlineItem->get_Count(); j++) {
                auto childOutlineItem = outlineItem->idx_get(j);
                std::cout << childOutlineItem->get_Title() << std::endl;
                std::cout << childOutlineItem->get_Italic() << std::endl;
                std::cout << childOutlineItem->get_Bold() << std::endl;
                std::cout << childOutlineItem->get_Color().ToString() << std::endl;
            }
        }
    }
}
```

## 读取书签的页码

使用 PdfBookmarkEditor 提取书签并打印标题、目标页和操作。缩进根据每个书签的层级(Level)构建。

1. 创建一个 [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/) 并绑定输入的 PDF。
1. 调用 [ExtractBookmarks()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/extractbookmarks/)。
1. 读取每个 [Bookmark](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/bookmark/) 的级别、标题、页码和操作并打印它们。
1. 关闭 [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/)。

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Facades/Bookmark.h>
#include <Aspose.PDF.Cpp/Facades/Bookmarks.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfBookmarkEditor.h>
#include <Aspose.PDF.Cpp/Page.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetBookmarkPageNumber(System::String inputFile)
{
    auto bookmarkEditor = MakeObject<PdfBookmarkEditor>();

    bookmarkEditor->BindPdf(inputFile);
    for (const auto& bookmark : bookmarkEditor->ExtractBookmarks()) {
        String levelSeparator = u"";
        for (int i = 0; i < bookmark->get_Level(); i++) {
            levelSeparator += u"----";
        }

        std::cout << levelSeparator << " Title: " << bookmark->get_Title() << std::endl;
        std::cout << levelSeparator << " Page Number: " << bookmark->get_PageNumber() << std::endl;
        std::cout << levelSeparator << " Page Action: " << bookmark->get_Action() << std::endl;
    }

    bookmarkEditor->Close();
}
```

## 更新子书签

选择第一个顶层书签的第一个子项，将其重命名为 Updated Outline，并启用粗体和斜体文本。输入必须包含该层级结构。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 从文档大纲树中获取第一个 [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/)。
1. 使用 [idx_get()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/idx_get/) 选择其第一个子节点。
1. 设置子标题、斜体标志和粗体标志。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void UpdateBookmarks(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto outline = document->get_Outlines()->idx_get(1);
    auto childOutline = outline->idx_get(1);
    childOutline->set_Title(u"Updated Outline");
    childOutline->set_Italic(true);
    childOutline->set_Bold(true);

    document->Save(outputFile);
}
```

## 展开顶级书签

将文档页面模式设置为 UseOutlines，并将每个顶层书签标记为打开。示例未递归地对每个后代设置 Open。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 将 [Document::set_PageMode()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/set_pagemode/) 设置为 UseOutlines。
1. 遍历顶层 [OutlineCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/)。
1. 将 [OutlineItemCollection::set_Open()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/set_open/) 设置为 true，以便每个项目。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/DOM/PageMode.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExpandedBookmarks(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->set_PageMode(PageMode::UseOutlines);
    for (int i = 1; i <= document->get_Outlines()->get_Count(); i++) {
        auto item = document->get_Outlines()->idx_get(i);
        item->set_Open(true);
    }
    document->Save(outputFile);
}
```
