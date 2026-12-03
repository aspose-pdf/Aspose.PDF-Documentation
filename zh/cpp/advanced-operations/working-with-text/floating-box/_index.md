---
title: 在 C++ 中使用 FloatingBox 进行 PDF 布局
linktitle: 使用 FloatingBox
type: docs
weight: 30
url: /zh/cpp/floating-box/
description: 使用 C++ 在 PDF 文档中创建带有边框、列、背景颜色、偏移和对齐的 FloatingBox 容器。
lastmod: "2026-12-03"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中构建浮动文本容器和列布局
Abstract: 使用 Aspose.PDF for C++ 将文本放置在 FloatingBox 容器中。配置边框、列宽和间距、背景颜色、绝对定位以及水平和垂直对齐。
---

FloatingBox 将段落组织在可配置的容器内。可用于带边框的文本块、列布局、背景以及定位的页面内容。下面的每个示例都会创建一个新的 PDF 文档。

## 开始之前

使用 Aspose.PDF for C++ 配置项目，并在有许可证时应用它。代码片段是从提供的示例中改编的独立函数：已删除示例项目的头文件和命名空间限定，而 PDF 操作被保留。请在每个函数中包含所示的头文件并从您的应用程序调用它们。需要的帮助函数已包含在同一代码块中。

将目标 PDF 路径作为 `outputFile` 传递。大多数函数会创建自己的文本，不使用 `inputFile`；读取文本、图像或字体的例外情况将在下文描述。请确保每个示例中使用的字体可用。

此处使用的主要 API 为 [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/), [ColumnInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/columninfo/), [BorderInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/), [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).

## 基础 FloatingBox 用法

### 创建带边框的文本容器

创建一个宽 400 点、高 30 点、带深绿色边框的 FloatingBox，禁用重复，并在将该框添加到页面段落之前添加文本片段。

1. 创建一个页面和一个宽 400 点、高 30 点、带深绿色边框的 [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/)。
1. 禁用框的重复，向框中添加文本片段，并将框添加到页面段落中。
1. 将 PDF 保存到 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateAndAddFloatingBox(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto box = MakeObject<FloatingBox>(400, 30);
    box->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1.5f, Color::get_DarkGreen()));
    box->set_IsNeedRepeating(false);
    String phrase = String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce quam odio, "
                           u"sollicitudin ac mauris vel, suscipit pellentesque nisi.");
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(phrase));

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

## 多列支持

### 将文本流入三列

根据页面宽度、边距和 10 点间隙计算列宽。为重复的 FloatingBox 配置三列，并添加十份提供的段落副本。

1. 创建一个页面，并根据页面宽度、边距和 10 点间隙计算列宽。
1. 配置一个带有三列以及计算得到的宽度和间距的重复 [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/)。
1. 将段落的十个副本添加到框中，并将框添加到页面。
1. 将 PDF 保存到 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/ColumnInfo.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void MultiColumnLayout(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->get_PageInfo()->set_Margin(MakeObject<MarginInfo>(36, 18, 36, 18));

    int columnCount = 3;
    int spacing = 10;
    double width = page->get_PageInfo()->get_Width() - page->get_PageInfo()->get_Margin()->get_Left() -
                   page->get_PageInfo()->get_Margin()->get_Right() - (columnCount - 1) * spacing;
    double columnWidth = width / 3;

    auto box = MakeObject<FloatingBox>();
    box->set_IsNeedRepeating(true);
    box->get_ColumnInfo()->set_ColumnWidths(String::Format(u"{0}", columnWidth) + String(u" ") +
                                            String::Format(u"{0}", columnWidth) + String(u" ") +
                                            columnWidth);
    box->get_ColumnInfo()->set_ColumnSpacing(String::Format(u"{0}", spacing));
    box->get_ColumnInfo()->set_ColumnCount(3);

    String phrase = String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce quam odio, "
                           u"sollicitudin ac mauris vel, suscipit pellentesque nisi.");
    for (int i = 0; i < 10; i++)
    {
        box->get_Paragraphs()->Add(MakeObject<TextFragment>(phrase));
    }

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

### 在每列中开始每个段落

使用相同的三栏布局，并在每个添加的片段上设置 IsFirstParagraphInColumn，以强制列的开始。

1. 创建一个页面，并配置一个可重复的 [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/)，使用三列并以 10 点的间距分隔。
1. 在将每个片段添加到盒子之前，启用 [IsFirstParagraphInColumn](https://reference.aspose.com/pdf/cpp/aspose.pdf/baseparagraph/)。
1. 将盒子添加到页面段落中。
1. 将 PDF 保存到 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/ColumnInfo.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void MultiColumnLayout2(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->get_PageInfo()->set_Margin(MakeObject<MarginInfo>(36, 18, 36, 18));

    int columnCount = 3;
    int spacing = 10;
    double width = page->get_PageInfo()->get_Width() - page->get_PageInfo()->get_Margin()->get_Left() -
                   page->get_PageInfo()->get_Margin()->get_Right() - (columnCount - 1) * spacing;
    double columnWidth = width / 3;

    auto box = MakeObject<FloatingBox>();
    box->set_IsNeedRepeating(true);
    box->get_ColumnInfo()->set_ColumnWidths(String::Format(u"{0}", columnWidth) + String(u" ") +
                                            String::Format(u"{0}", columnWidth) + String(u" ") +
                                            columnWidth);
    box->get_ColumnInfo()->set_ColumnSpacing(String::Format(u"{0}", spacing));
    box->get_ColumnInfo()->set_ColumnCount(3);

    String phrase = String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce quam odio, "
                           u"sollicitudin ac mauris vel, suscipit pellentesque nisi.");
    for (int i = 0; i < 10; i++)
    {
        auto text = MakeObject<TextFragment>(phrase);
        text->set_IsFirstParagraphInColumn(true);
        box->get_Paragraphs()->Add(text);
    }

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

## 背景和定位

### 设置背景颜色

创建一个 400×30 点的盒子，背景为浅绿色，并禁用重复。

1. 创建一个页面和一个 400×30 点的 [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/)，背景为浅绿色。
1. 禁用重复，将文本添加到盒子中，并将盒子添加到页面段落。
1. 将 PDF 保存到 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void BackgroundSupport(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto box = MakeObject<FloatingBox>(400, 30);
    box->set_BackgroundColor(Color::get_LightGreen());
    box->set_IsNeedRepeating(false);
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example")));

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

### 使用偏移定位盒子

将 Top 设置为 45，Left 设置为 15，选择绝对定位，并在两个普通文本片段之间添加有边框的框。

1. 创建一个带边框的 [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) 并向其添加文本片段。
1. 将 `Top` 设置为 45，`Left` 设置为 15，定位模式设置为 `Absolute`。
1. 将该框插入页面段落中的两个文本片段之间。
1. 将 PDF 保存到 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/ParagraphPositioningMode.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void OffsetSupport(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto box = MakeObject<FloatingBox>(400, 30);
    box->set_Top(45);
    box->set_Left(15);
    box->set_PositioningMode(ParagraphPositioningMode::Absolute);
    box->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1.5f, Color::get_DarkGreen()));
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example 1")));

    page->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example 2")));
    page->get_Paragraphs()->Add(box);
    page->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example 3")));

    document->Save(outputFile);
}
```

### 对齐浮动容器

创建三个右对齐的 100×100 点带边框的框。比较底部、居中和顶部的垂直对齐方式。

1. 创建一个 [page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) 和三个带有文本的 100×100 点带边框的框。
1. 将框右对齐，并分别将垂直对齐设置为底部、居中和顶部。
1. 将所有三个框添加到页面段落中。
1. 将 PDF 保存到 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AlignTextToFloat(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto floatBox = MakeObject<FloatingBox>(100, 100);
    floatBox->set_VerticalAlignment(VerticalAlignment::Bottom);
    floatBox->set_HorizontalAlignment(HorizontalAlignment::Right);
    floatBox->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"FloatingBox_bottom")));
    floatBox->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Blue()));
    page->get_Paragraphs()->Add(floatBox);

    auto floatBox2 = MakeObject<FloatingBox>(100, 100);
    floatBox2->set_VerticalAlignment(VerticalAlignment::Center);
    floatBox2->set_HorizontalAlignment(HorizontalAlignment::Right);
    floatBox2->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"FloatingBox_center")));
    floatBox2->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Blue()));
    page->get_Paragraphs()->Add(floatBox2);

    auto floatBox3 = MakeObject<FloatingBox>(100, 100);
    floatBox3->set_VerticalAlignment(VerticalAlignment::Top);
    floatBox3->set_HorizontalAlignment(HorizontalAlignment::Right);
    floatBox3->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"FloatingBox_top")));
    floatBox3->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Blue()));
    page->get_Paragraphs()->Add(floatBox3);

    document->Save(outputFile);
}
```

## 相关文本主题

- [处理文本 ](/pdf/zh/cpp/working-with-text/)
- [在 C++ 中向 PDF 添加文本 ](/pdf/zh/cpp/add-text-to-pdf-file/)
- [在 C++ 中向 PDF 文本添加工具提示 ](/pdf/zh/cpp/pdf-tooltip/)
- [使用 C++ 替换 PDF 中的文本 ](/pdf/zh/cpp/replace-text-in-pdf/)
- [在 C++ 中旋转 PDF 文本 ](/pdf/zh/cpp/rotate-text-inside-pdf/)
- [在 C++ 中搜索并提取 PDF 文本 ](/pdf/zh/cpp/search-and-get-text-from-pdf/)
- [在 C++ 中格式化 PDF 文本 ](/pdf/zh/cpp/text-formatting-inside-pdf/)

有关其他类型和成员，请参阅 [Aspose.PDF for C++ API reference](https://reference.aspose.com/pdf/cpp/).
