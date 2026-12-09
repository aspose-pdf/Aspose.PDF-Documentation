---
title: "在 C++ 中使用 FloatingBox 实现 PDF 布局"
linktitle: "使用 FloatingBox"
type: docs
weight: 30
url: /zh/cpp/floating-box/
description: "在 PDF 文档中，使用 C++ 创建带有边框、列、背景颜色、偏移量及对齐方式的 FloatingBox 容器。"
lastmod: "2026-12-09"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中构建浮动文本容器及列布局"
Abstract: "将文本置于 FloatingBox 容器内，并使用 Aspose.PDF for C++ 进行配置；可设置边框、列宽与间距、背景颜色、绝对定位，以及水平和垂直对齐方式。"
---

FloatingBox 将段落组合进一个可配置的容器中，适用于带边框的文本块、列布局、背景及页面内容定位等场景。以下每个示例均会创建新的 PDF 文档。

## 开始之前

配置支持 Aspose.PDF for C++ 的 C++ 项目，并在可用时应用您的许可证。各代码片段为从所提供示例中提取的独立函数：已移除示例项目中的头文件及命名空间限定，而 PDF 操作则予以保留。请包含每个函数所需的头文件，并在您的应用程序中调用该函数。如有需要，辅助函数将包含在同一代码块中。

将目标 PDF 路径作为 `outputFile` 传入。多数函数会自行生成文本，不使用 `inputFile`；而读取文本、图像或字体的例外情况将在下方说明。请确保每个示例所指定的字体均已可用。

此处使用的主要 API 包括 [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/)、[ColumnInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/columninfo/)、[BorderInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/)、[TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)。

## FloatingBox 基本用法

### 创建带边框的文本容器

创建一个尺寸为 400×30 磅的浮动框，设置深绿色边框，禁用重复，并在将该框添加到页面段落之前先添加一段文本内容。

1. 创建一个页面以及一个尺寸为 400×30 磅的 [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/)，并设置深绿色边框。
1. 禁用框的重复功能，向框内添加一段文本内容，并将该框添加到页面段落中。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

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

## 多栏支持

### 将文本流式排版为三栏布局

根据页面宽度、页边距及 10 点间距计算列宽。在重复的 FloatingBox 上配置三列，并添加所提供的段落的十份副本。

1. 创建页面，并根据页面宽度、页边距及 10 点间距计算列宽。
1. 配置一个重复的 [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/)，包含三列，并应用计算所得的列宽与间距。
1. 将十份该段落副本添加至该框中，并将该框添加至页面。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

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

### 让每段段落从列首开始

使用相同的三列布局，并为每个添加的片段设置 IsFirstParagraphInColumn 属性，以强制每段从列首开始。

1. 创建页面并配置一个重复的 [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/)，其中包含三列，列间间隔为 10 点。
1. 在将每个片段添加到框中之前，先在该片段上启用 [IsFirstParagraphInColumn](https://reference.aspose.com/pdf/cpp/aspose.pdf/baseparagraph/)。
1. 将该框添加到页面段落中。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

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

## 背景与定位

### 设置背景色

创建一个尺寸为 400×30 像素、背景色为浅绿色且禁用重复的框。

1. 创建一个页面，并在其中添加一个 400×30 像素的 [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/)，背景色为浅绿色。
1. 禁用重复，向该框中添加文本，并将该框添加到页面段落中。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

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

### 使用偏移量定位一个框

将“顶部”设为 45，“左侧”设为 15，选择“绝对定位”，并在两段普通文本之间插入带边框的框。

1. 创建一个带边框的 [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/)，并向其中添加一段文本。
1. 将 `Top` 设为 45，`Left` 设为 15，定位模式设为 `Absolute`。
1. 在页面段落中的两段文本之间插入该框。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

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

创建三个边框为 100×100 点的方框，并向右对齐。比较底部、居中和顶部的垂直对齐方式。

1. 创建一个 [page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) 以及三个带有边框、尺寸为 100×100 点且包含文本的方框。
1. 将方框右对齐，并分别将垂直对齐方式设置为底部、居中和顶部。
1. 将这三个方框全部添加到页面段落中。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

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

- [文本操作](/pdf/zh/cpp/working-with-text/)
- [在 C++ 中向 PDF 添加文本](/pdf/zh/cpp/add-text-to-pdf-file/)
- [在 C++ 的 PDF 文本中添加工具提示](/pdf/zh/cpp/pdf-tooltip/)
- [使用 C++ 在 PDF 中替换文本](/pdf/zh/cpp/replace-text-in-pdf/)
- [使用 C++ 旋转 PDF 文本](/pdf/zh/cpp/rotate-text-inside-pdf/)
- [使用 C++ 搜索并提取 PDF 文本](/pdf/zh/cpp/search-and-get-text-from-pdf/)
- [使用 C++ 格式化 PDF 文本](/pdf/zh/cpp/text-formatting-inside-pdf/)

有关其他类型和成员，请参阅 [Aspose.PDF C++ API 参考](https://reference.aspose.com/pdf/cpp/)。
