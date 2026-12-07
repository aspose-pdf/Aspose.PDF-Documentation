---
title: 在 C++ 中添加 PDF 页眉和页脚
linktitle: 添加页眉和页脚
type: docs
weight: 20
url: /zh/cpp/add-headers-and-footers-of-pdf-file/
description: 使用 Aspose.PDF for C++ 向 PDF 页眉和页脚添加文本、图像、HTML、LaTeX、表格和页码占位符。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中创建包含混合内容的 PDF 页眉和页脚
Abstract: 了解如何使用 Aspose.PDF for C++ 向 PDF 页眉和页脚添加文本、图像、HTML、LaTeX 和表格内容。示例还演示了页码占位符的使用。
---

使用 Aspose.PDF for C++ 向 PDF 页眉和页脚添加文本、图像、HTML、LaTeX、表格和页码占位符。

## 添加文本页眉和页脚

1. 为页眉和页脚创建单独的 [HeaderFooter](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerfooter/) 对象。
1. 向每个对象添加一个 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)。
1. 使用 [MarginInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/margininfo/) 设置边距。
1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).。
1. 将页眉和页脚分配给每个 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Generator/HeaderFooter.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddHeaderAndFooterAsText(System::String inputFile, System::String outputFile)
{
    auto header = MakeObject<HeaderFooter>();
    header->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Demo header"));

    auto footer = MakeObject<HeaderFooter>();
    footer->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Demo footer"));

    auto margin = MakeObject<MarginInfo>();
    margin->set_Left(50);
    margin->set_Top(20);
    header->set_Margin(margin);
    footer->set_Margin(margin);

    auto document = MakeObject<Document>(inputFile);

    for (int i = 1; i <= document->get_Pages()->get_Count(); i++) {
        document->get_Pages()->idx_get(i)->set_Header(header);
        document->get_Pages()->idx_get(i)->set_Footer(footer);
    }
    document->Save(outputFile);
}
```

## 添加图像页眉和页脚

1. 使用 imageFile 创建单独的 [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) 对象。
1. 将每个图像添加到一个 [HeaderFooter](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerfooter/) 中。
1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 设置边距并将页眉和页脚分配给每个 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/HeaderFooter.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;

void AddHeaderAndFooterAsImage(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto headerImage = MakeObject<Image>();
    headerImage->set_File(imageFile);
    auto header = MakeObject<HeaderFooter>();
    header->get_Paragraphs()->Add(headerImage);

    auto footerImage = MakeObject<Image>();
    footerImage->set_File(imageFile);
    auto footer = MakeObject<HeaderFooter>();
    footer->get_Paragraphs()->Add(footerImage);

    auto document = MakeObject<Document>(inputFile);

    for (int i = 1; i <= document->get_Pages()->get_Count(); i++) {
        auto margin = MakeObject<MarginInfo>();
        margin->set_Left(50);
        header->set_Margin(margin);
        footer->set_Margin(margin);
        document->get_Pages()->idx_get(i)->set_Header(header);
        document->get_Pages()->idx_get(i)->set_Footer(footer);
    }
    document->Save(outputFile);
}
```

## 添加 HTML 页眉和页脚

提供的 README 报告此示例已编译，但在使用 SDK 26.7.0 保存时从 HtmlFragment::ConvertToPages 抛出异常。API 用法已保留；请使用您使用的 SDK 版本进行验证。

1. 创建两个 [HeaderFooter](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerfooter/) 对象。
1. 向每个对象添加 [HtmlFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlfragment/) 内容并设置边距。
1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 将页眉和页脚分配给每个 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/HeaderFooter.h>
#include <Aspose.PDF.Cpp/Generator/HtmlFragment.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;

// Port of AddHeaderFooterExamples.addHeaderAndFooterAsHtml.
// SDK 26.7.0 throws from HtmlFragment::ConvertToPages when saving this example.
void AddHeaderAndFooterAsHtml(System::String inputFile, System::String outputFile)
{
    auto header = MakeObject<HeaderFooter>();
    header->get_Paragraphs()->Add(MakeObject<HtmlFragment>(u"This is an HTML <strong>Header</strong>"));

    auto footer = MakeObject<HeaderFooter>();
    footer->get_Paragraphs()->Add(MakeObject<HtmlFragment>(u"Powered by <i>Aspose.PDF</i>"));

    auto margin = MakeObject<MarginInfo>();
    margin->set_Left(50);
    margin->set_Top(20);
    header->set_Margin(margin);
    footer->set_Margin(margin);

    auto document = MakeObject<Document>(inputFile);

    for (int i = 1; i <= document->get_Pages()->get_Count(); i++) {
        document->get_Pages()->idx_get(i)->set_Header(header);
        document->get_Pages()->idx_get(i)->set_Footer(footer);
    }
    document->Save(outputFile);
}
```

## 添加 LaTeX 页眉和页脚

页脚包括提供的文字年份 2025 并插入总页数。请为您的文档保留或修改此示例内容。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 读取页数。
1. 为每页创建包含 [TeXFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/texfragment/) 内容的 [HeaderFooter](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerfooter/) 对象。
1. 将页眉和页脚分配给 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/HeaderFooter.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/TeXFragment.h>

using namespace System;
using namespace Aspose::Pdf;

void AddHeaderAndFooterAsLatex(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    int pageCount = document->get_Pages()->get_Count();
    for (int i = 1; i <= pageCount; i++) {
        auto header = MakeObject<HeaderFooter>();
        header->get_Paragraphs()->Add(MakeObject<TeXFragment>(u"This is a LaTeX Header. \\today\\", true));

        auto footer = MakeObject<HeaderFooter>();
        footer->get_Paragraphs()->Add(MakeObject<TeXFragment>(String::Format(u"\\copyright\\ 2025 My Company -- Page \\thepage\\ is {0}", pageCount), true));

        document->get_Pages()->idx_get(i)->set_Header(header);
        document->get_Pages()->idx_get(i)->set_Footer(footer);
    }
    document->Save(outputFile);
}
```

## 添加表格页眉和页脚

列宽使用示例的固定值 594 以及页眉或页脚的边距。请根据不同的页面尺寸进行调整。

1. 使用来自 [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/) 的 Arial 配置页眉和页脚 [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) 对象。
1. 创建 [HeaderFooter](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerfooter/) 对象并为每个对象添加一个 [Table](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/)。
1. 用页眉和页脚文本填充表格并设置页边距。
1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 将页眉和页脚分配给每个 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Generator/HeaderFooter.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddHeaderAndFooterAsTable(System::String inputFile, System::String outputFile)
{
    auto textStateHeader = MakeObject<TextState>();
    textStateHeader->set_Font(FontRepository::FindFont(u"Arial"));
    textStateHeader->set_FontSize(12);
    textStateHeader->set_HorizontalAlignment(HorizontalAlignment::Center);

    auto textStateFooter = MakeObject<TextState>();
    textStateFooter->set_Font(FontRepository::FindFont(u"Arial"));
    textStateFooter->set_FontSize(12);
    textStateFooter->set_HorizontalAlignment(HorizontalAlignment::Left);

    auto header = MakeObject<HeaderFooter>();
    auto footer = MakeObject<HeaderFooter>();

    auto tableHeader = MakeObject<Table>();
    tableHeader->set_ColumnWidths(String::Format(u"{0}", 594 - header->get_Margin()->get_Left() - header->get_Margin()->get_Right()));
    tableHeader->get_Rows()->Add()->get_Cells()->Add(u"This is a Table Header", textStateHeader);

    auto table = MakeObject<Table>();
    table->set_ColumnWidths(String::Format(u"{0}", 594 - footer->get_Margin()->get_Left() - footer->get_Margin()->get_Right()));
    table->get_Rows()->Add()->get_Cells()->Add(u"Powered by Aspose.PDF", textStateFooter);

    header->get_Paragraphs()->Add(tableHeader);
    footer->get_Paragraphs()->Add(table);
    footer->get_Margin()->set_Left(150);

    auto document = MakeObject<Document>(inputFile);

    for (int i = 1; i <= document->get_Pages()->get_Count(); i++) {
        document->get_Pages()->idx_get(i)->set_Header(header);
        document->get_Pages()->idx_get(i)->set_Footer(footer);
    }
    document->Save(outputFile);
}
```

## 使用页码占位符

1. 创建 [HeaderFooter](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerfooter/) 对象。
1. 使用 $p 表示页码、$P 表示总页数，添加 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) 内容。
1. 设置页边距。
1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 将页眉和页脚分配给每个 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Generator/HeaderFooter.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void UsingHeaderAndFooterForPageNumbering(System::String inputFile, System::String outputFile)
{
    auto header = MakeObject<HeaderFooter>();
    header->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Page $p from $P"));

    auto footer = MakeObject<HeaderFooter>();
    footer->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Page $p / $P"));

    auto margin = MakeObject<MarginInfo>();
    margin->set_Left(50);
    margin->set_Top(20);
    header->set_Margin(margin);
    footer->set_Margin(margin);

    auto document = MakeObject<Document>(inputFile);

    for (int i = 1; i <= document->get_Pages()->get_Count(); i++) {
        document->get_Pages()->idx_get(i)->set_Header(header);
        document->get_Pages()->idx_get(i)->set_Footer(footer);
    }
    document->Save(outputFile);
}
```
