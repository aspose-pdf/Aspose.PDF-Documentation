---
title: "在 C++ 中创建一个包含图像、文本和表格的 PDF"
linktitle: "创建一个复杂的 PDF"
type: docs
weight: 30
url: /zh/cpp/complex-pdf-example/
description: "使用 Aspose.PDF for C++ 构建一个 PDF，其中包含图像、带样式的标题和段落，以及一个两列表格。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ PDF 中组合图像、样式化文本和表格"
Abstract: "使用 Aspose.PDF for C++ 创建一个 PDF，其中包含图像、居中标题、描述性文本以及格式化的时刻表。示例中配置了表格边框、单元格内边距、表头颜色以及十行示例出发时间。"
---

ComplexExample 函数在新的 PDF 中组合了图像、标题、描述性文本和两列表格。其渡轮标题和出发时间为示例内容。

配置 Aspose.PDF for C++ SDK，并使 Arial、Times New Roman 和 Helvetica 字体可用。提供图像路径作为 imageFile，并提供一个可写的 PDF 路径作为 outputFile。

## 构建文档内容

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并添加一个包含 [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) 的页面。
1. 使用 [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/)（20, 730, 120, 830）添加图像文件 [Page::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addimage/)。
1. 创建一个使用 Arial 字体、字号 24 点、居中对齐、源位置为 (130, 720) 的标题 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)。
1. 将标题添加到页面 [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) 集合中。
1. 创建一个使用 Times New Roman 字体、字号 14 点、左对齐的描述 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)，然后将其添加到页面。
1. 创建一个包含两列的 [Table](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/)，每列宽度为 200 单位。
1. 通过 [BorderInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/) 配置表格和单元格边框，通过 [MarginInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/margininfo/) 设置内边距，并通过 [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/) 设置默认单元格字体。
1. 通过 [Rows::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/rows/add/) 添加一个标题行，包含“出发城市”和“出发岛屿”单元格，灰色背景和 WhiteSmoke 文本。
1. 通过 [Rows](https://reference.aspose.com/pdf/cpp/aspose.pdf/rows/) 和 [Cells](https://reference.aspose.com/pdf/cpp/aspose.pdf/cells/) 添加十行数据，从 06:00 开始，每个单元格后递增 30 分钟。
1. 将表格添加到页面 [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) 集合中。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/Position.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ComplexExample(String imageFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->AddImage(imageFile, MakeObject<Rectangle>(20, 730, 120, 830));
    auto header = MakeObject<TextFragment>(u"New ferry routes in Fall 2029");
    header->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
    header->get_TextState()->set_FontSize(24);
    header->set_HorizontalAlignment(HorizontalAlignment::Center);
    header->set_Position(MakeObject<Position>(130, 720));
    page->get_Paragraphs()->Add(header);
    auto description = MakeObject<TextFragment>(u"Visitors must buy tickets online and tickets are limited to 5,000 per day. "
        u"Ferry service is operating at half capacity and on a reduced schedule. Expect lineups.");
    description->get_TextState()->set_Font(FontRepository::FindFont(u"Times New Roman"));
    description->get_TextState()->set_FontSize(14);
    description->set_HorizontalAlignment(HorizontalAlignment::Left);
    page->get_Paragraphs()->Add(description);
    auto table = MakeObject<Table>();
    table->set_ColumnWidths(u"200 200");
    table->set_Border(MakeObject<BorderInfo>(BorderSide::Box, 1.0f, Color::get_DarkSlateGray()));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::Box, 0.5f, Color::get_Black()));
    table->set_DefaultCellPadding(MakeObject<MarginInfo>(4.5, 4.5, 4.5, 4.5));
    table->get_Margin()->set_Bottom(10);
    table->get_DefaultCellTextState()->set_Font(FontRepository::FindFont(u"Helvetica"));
    auto row = table->get_Rows()->Add();
    for (const auto& title : {u"Departs City", u"Departs Island"}) {
        auto cell = row->get_Cells()->Add(title);
        cell->set_BackgroundColor(Color::get_Gray());
        cell->get_DefaultCellTextState()->set_ForegroundColor(Color::get_WhiteSmoke());
    }
    int minutes = 6 * 60;
    for (int index = 0; index < 10; ++index) {
        row = table->get_Rows()->Add();
        for (int column = 0; column < 2; ++column, minutes += 30) {
            row->get_Cells()->Add(String::Format(u"{0:D2}:{1:D2}", minutes / 60, minutes % 60));
        }
    }
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

运行 ComplexExample(imageFile, outputFile) 后，检查保存的 PDF，以确认图像位置、文本格式和表格布局。
