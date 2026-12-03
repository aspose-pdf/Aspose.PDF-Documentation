---
title: 使用 C++ 在 PDF 中替换文本
linktitle: 替换文本
type: docs
weight: 40
url: /zh/cpp/replace-text-in-pdf/
description: 使用 C++ 替换 PDF 文本和字体，调整替换布局，并从文档、页面或区域中移除文本。
lastmod: "2026-12-03"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中查找、替换、调整大小并移除 PDF 文本
Abstract: 使用 TextFragmentAbsorber 和 TextReplaceOptions 修改现有 PDF 内容。这些示例涵盖全文和局部替换、字体更改、替换适配以及可见或不可见文本的删除。
---

使用 TextFragmentAbsorber 定位现有 PDF 文本并更新匹配的片段。当新文本需要适配不同的矩形时，配置替换选项。这些示例针对文本内容操作，而不是嵌入扫描图像中的文本。

## 开始之前

使用 Aspose.PDF for C++ 配置 C++ 项目，并在有许可证时应用它。代码片段是从提供的示例中改编的独立函数：已删除示例项目的头文件和命名空间限定，保留了 PDF 操作。请在每个函数中包含所示的头文件，并在应用程序中调用它们。需要时，辅助函数已包含在同一块中。

将现有 PDF 路径作为 `inputFile` 传入。访问第 2 页的示例需要至少两页。将目标 PDF 路径作为 `outputFile` 传入。

此处使用的主要 API 包括 [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/)、[TextReplaceOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textreplaceoptions/)、[TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/)、[TextEditOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/texteditoptions/)、[FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/)。

## 替换文本

### 替换所有页面上的文本

在每页中搜索字面短语 PDF，并将每个匹配项替换为 pdf，然后保存修改后的文档。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开，并为字面短语 `PDF` 创建 [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/)。
1. 访问所有页面并将每个匹配项的文本设置为 `pdf`。
1. 将 PDF 保存到 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextOnAllPages(String inputFile, String outputFile)
{
    String searchPhrase = String(u"PDF");
    String replacePhrase = String(u"pdf");

    {
        auto document = MakeObject<Document>(inputFile);
        auto absorber = MakeObject<TextFragmentAbsorber>(searchPhrase);
        document->get_Pages()->Accept(absorber);

        for (auto fragment : absorber->get_TextFragments())
        {
            fragment->set_Text(replacePhrase);
        }

        document->Save(outputFile);
    }
}
```

### 在页面区域替换文本

仅在第 1 页，将搜索范围限制在矩形 (300, 442, 500, 742) 中，以查找 doc，并将匹配项替换为 DOC。

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)，并为 `doc` 创建一个 [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/)。
1. 使用 [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/) 将搜索范围限制在第 1 页的 (300, 442, 500, 742) 区域。
1. 将每个匹配片段的文本设置为 `DOC`。
1. 将 PDF 保存到 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextInParticularPageRegion(String inputFile, String outputFile)
{
    String searchPhrase = String(u"doc");
    String replacePhrase = String(u"DOC");

    {
        auto document = MakeObject<Document>(inputFile);
        auto absorber = MakeObject<TextFragmentAbsorber>(searchPhrase);
        absorber->get_TextSearchOptions()->set_LimitToPageBounds(true);
        absorber->get_TextSearchOptions()->set_Rectangle(
            MakeObject<Aspose::Pdf::Rectangle>(300, 442, 500, 742, true));
        document->get_Pages()->idx_get(1)->Accept(absorber);

        for (auto fragment : absorber->get_TextFragments())
        {
            fragment->set_Text(replacePhrase);
        }

        document->Save(outputFile);
    }
}
```

### 在不设置字体大小的情况下调整替换宽度

获取第 1 页的第一个片段，将左矩形边缘向内移动 50 点，右边缘也向内移动 50 点，并复制其文本。示例使用 AdjustSpaceWidth 并未显式更改字体大小。

1. 将 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)，并使用 [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) 获取第 1 页的第一个文本片段。
1. 将其矩形的两个水平边缘向内移动 50 点。
1. 在替换选项中设置矩形和 [AdjustSpaceWidth](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textreplaceoptions/)，然后将片段文本替换为其本身的两份副本。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 将 PDF 保存到 `outputFile`。

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextAndResizeAndShiftWithoutChangingFontSize(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);
    String text = fragment->get_Text();
    auto rectangle = fragment->get_Rectangle();
    rectangle->set_LLX(rectangle->get_LLX() + 50);
    rectangle->set_URX(rectangle->get_URX() - 50);
    fragment->get_ReplaceOptions()->set_Rectangle(rectangle);
    fragment->get_ReplaceOptions()->set_ReplaceAdjustmentAction(
        TextReplaceOptions::ReplaceAdjustment::AdjustSpaceWidth);
    fragment->set_Text(text + String(u" ") + text);

    document->Save(outputFile);
}
```

### 使用基于页面的替换矩形

获取第 1 页上的第一个片段，并设置一个基于页面 MediaBox 的替换矩形，左、右和顶部内边距为 20 点。复制该片段文本并使用 AdjustSpaceWidth。

1. 将 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开，并选择第 1 页上的第一个文本片段。
1. 从页面 [MediaBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) 构建一个矩形，左、右和顶部内边距为 20 点。
1. 在替换选项中设置矩形和 [AdjustSpaceWidth](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textreplaceoptions/)，然后将片段文本加倍。
1. 将 PDF 保存到 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextAndResizeAndShiftParagraph(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);
    String text = fragment->get_Text();
    auto mediaBox = document->get_Pages()->idx_get(1)->get_MediaBox();
    auto rectangle = MakeObject<Aspose::Pdf::Rectangle>(
        mediaBox->get_LLX() + 20, mediaBox->get_LLY(),
        mediaBox->get_URX() - 20, mediaBox->get_URY() - 20);
    fragment->get_ReplaceOptions()->set_Rectangle(rectangle);
    fragment->get_ReplaceOptions()->set_ReplaceAdjustmentAction(
        TextReplaceOptions::ReplaceAdjustment::AdjustSpaceWidth);
    fragment->set_Text(text + String(u" ") + text);

    document->Save(outputFile);
}
```

### 将替换文本缩放以填满矩形

获取第 1 页的第一个片段，将替换矩形设置为 (100, 300, 512, 692)，并复制该文本。将 ScaleToFill 与 AdjustSpaceWidth 一起使用。

1. 将 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)，并选择第 1 页的第一个文本片段。
1. 将替换边界设置为 (100, 300, 512, 692)，并选择 [AdjustSpaceWidth](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textreplaceoptions/) 和 `ScaleToFill`。
1. 将片段文本替换为其自身的两份副本。
1. 将 PDF 保存至 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextAndResizeAndExpandFont(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);
    String text = fragment->get_Text();
    fragment->get_ReplaceOptions()->set_Rectangle(
        MakeObject<Aspose::Pdf::Rectangle>(100, 300, 512, 692, true));
    fragment->get_ReplaceOptions()->set_ReplaceAdjustmentAction(
        TextReplaceOptions::ReplaceAdjustment::AdjustSpaceWidth);
    fragment->get_ReplaceOptions()->set_FontSizeAdjustmentAction(
        TextReplaceOptions::FontSizeAdjustment::ScaleToFill);
    fragment->set_Text(text + String(u" ") + text);

    document->Save(outputFile);
}
```

### 缩小替换文本以适应

获取第 1 页的第一个片段，并保留其原始矩形作为替换边界。复制其文本并将 ShrinkToFit 与 AdjustSpaceWidth 结合使用。如果页面没有文本片段，每个首片段示例都会抛出异常。

1. 将 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开，并选择第 1 页的第一个文本片段。
1. 使用片段的原始矩形作为替换边界，并选择 [ShrinkToFit](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textreplaceoptions/) 和 `AdjustSpaceWidth`。
1. 将片段文本替换为其自身的两份拷贝。
1. 将 PDF 保存到 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextAndFitTextIntoRectangle(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);
    String text = fragment->get_Text();
    fragment->get_ReplaceOptions()->set_Rectangle(fragment->get_Rectangle());
    fragment->get_ReplaceOptions()->set_FontSizeAdjustmentAction(
        TextReplaceOptions::FontSizeAdjustment::ShrinkToFit);
    fragment->get_ReplaceOptions()->set_ReplaceAdjustmentAction(
        TextReplaceOptions::ReplaceAdjustment::AdjustSpaceWidth);
    fragment->set_Text(text + String(u" ") + text);

    document->Save(outputFile);
}
```

### 替换占位符并设置其样式

在所有页面中搜索文字占位符 [Long_placeholder_Long_placeholder] 并将其替换为 John Smith, South Development Studio。设置字体为 Calibri，字号 12 磅，文字颜色为海军蓝。提供的实现并未显式配置段落重新布局或替换调整。

1. 将 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开，并在所有页面中搜索文字占位符 `[Long_placeholder_Long_placeholder]`。
1. 将每个匹配项替换为 John Smith, South Development Studio。
1. 将替换文本设置为 12 磅 Calibri，颜色为海军蓝。
1. 将 PDF 保存至 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AutomaticallyRearrangePageContents(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(String(u"[Long_placeholder_Long_placeholder]"));
    document->get_Pages()->Accept(absorber);

    for (auto textFragment : absorber->get_TextFragments())
    {
        textFragment->set_Text(String(u"John Smith, South Development Studio"));
        textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Calibri")));
        textFragment->get_TextState()->set_FontSize(12);
        textFragment->get_TextState()->set_ForegroundColor(Color::get_Navy());
    }

    document->Save(outputFile);
}
```

### 替换正则表达式的匹配项

在第 1 页，查找匹配四位数字、一个连字符和四位数字的值。将它们替换为 ABC1-2XZY，并应用 Verdana 字体、蓝色前景色和淡绿色背景。

1. 将 PDF 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开，并启用正则表达式搜索四位数字、一个连字符以及另外四位数字。
1. 访问第 1 页，并将每个匹配项替换为 `ABC1-2XZY`。
1. 对每个替换项应用 Verdana、蓝色前景和淡绿色背景。
1. 将 PDF 保存到 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <system/text/regularexpressions/regex.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextBasedOnRegex(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(
        MakeObject<System::Text::RegularExpressions::Regex>(String(u"\\d{4}-\\d{4}")));
    absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(true));
    document->get_Pages()->idx_get(1)->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        fragment->set_Text(String(u"ABC1-2XZY"));
        fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Verdana")));
        fragment->get_TextState()->set_FontSize(12);
        fragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
        fragment->get_TextState()->set_BackgroundColor(Color::get_LightGreen());
    }

    document->Save(outputFile);
}
```

## 替换字体并删除未使用的字体

### 替换特定字体

搜索所有页面，并仅将字体名称为 Arial-BoldMT 的文本片段更改为 Verdana。

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开 PDF，并从所有页面中收集文本片段。
1. 检查每个片段的字体名称，并将 `Arial-BoldMT` 的片段字体设置为 Verdana。
1. 将 PDF 保存至 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceFonts(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    document->get_Pages()->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        if (String(u"Arial-BoldMT") == fragment->get_TextState()->get_Font()->get_FontName())
        {
            fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Verdana")));
        }
    }

    document->Save(outputFile);
}
```

### 替换字体并移除未使用的资源

创建带有 RemoveUnusedFonts 的 TextEditOptions，遍历所有页面，并将每个找到的片段字体更改为 Times New Roman。此示例还会替换字体；它不仅仅是资源清理操作。

1. 将 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)，并创建一个 [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/)，将 [TextEditOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/texteditoptions/) 设置为移除未使用的字体。
1. 遍历每一页并将每个收集到的片段的字体设置为 Times New Roman。
1. 将 PDF 保存到 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextEditOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveUnusedFonts(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto options = MakeObject<TextEditOptions>(TextEditOptions::FontReplace::RemoveUnusedFonts);
    auto absorber = MakeObject<TextFragmentAbsorber>(options);
    document->get_Pages()->Accept(absorber);

    for (auto textFragment : absorber->get_TextFragments())
    {
        textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    }

    document->Save(outputFile);
}
```

## 删除文本

### 从文档中删除文本

使用文档调用 RemoveAllText 来删除所有页面的文本内容，然后保存结果。

1. 将输入的 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 将文档传递给 [RemoveAllText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/removealltext/) 以删除所有页面的文本。
1. 将 PDF 保存到 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveAllTextUsingAbsorber1(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->RemoveAllText(document);
    document->Save(outputFile);
}
```

### 从一页中删除文本

仅对第 1 页调用 RemoveAllText。其他页面未传递给删除方法。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开并检索第 1 页。
1. 将该页传递给 [RemoveAllText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/removealltext/)。
1. 将 PDF 保存到 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveAllTextUsingAbsorber2(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->RemoveAllText(document->get_Pages()->idx_get(1));
    document->Save(outputFile);
}
```

### 从页面区域中删除文本

从第 1 页的矩形 (10, 200, 120, 600) 中删除文本。此示例不会删除所有页面内容或处理其他页面。

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并检索第 1 页。
1. 将第 1 页和矩形 (10, 200, 120, 600) 传递给 [RemoveAllText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/removealltext/)。
1. 将 PDF 保存到 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveAllTextUsingAbsorber3(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->RemoveAllText(document->get_Pages()->idx_get(1),
                            MakeObject<Aspose::Pdf::Rectangle>(10, 200, 120, 600, true));
    document->Save(outputFile);
}
```

### 删除不可见的文本碎片

遍历所有页面，将 replacement adjustment 设置为 None。仅在 fragment 的 TextState::Invisible 标志为 true 时，将 fragment 文本设置为 String::Empty。这并未涵盖所有可能的隐藏内容形式。

1. 将 PDF 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开，并配置一个 [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/)，其 replacement adjustment 设置为 `None`。
1. 遍历每一页，检查每个 fragment 的 [Invisible](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/) 标志。
1. 将标记为不可见的 fragment 文本设置为 `String::Empty`。
1. 将 PDF 保存到 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveHiddenText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto textAbsorber = MakeObject<TextFragmentAbsorber>();
    textAbsorber->set_TextReplaceOptions(
        MakeObject<TextReplaceOptions>(TextReplaceOptions::ReplaceAdjustment::None));
    document->get_Pages()->Accept(textAbsorber);

    for (auto &fragment : textAbsorber->get_TextFragments())
    {
        if (fragment->get_TextState()->get_Invisible())
        {
            fragment->set_Text(String::Empty);
        }
    }

    document->Save(outputFile);
}
```

## 相关文本主题

- [使用文本 ](/pdf/zh/cpp/working-with-text/)
- [在 C++ 中向 PDF 添加文本 ](/pdf/zh/cpp/add-text-to-pdf-file/)
- [在 C++ 中为 PDF 文本添加工具提示 ](/pdf/zh/cpp/pdf-tooltip/)
- [在 C++ 中使用 FloatingBox 进行 PDF 布局 ](/pdf/zh/cpp/floating-box/)
- [在 C++ 中旋转 PDF 文本 ](/pdf/zh/cpp/rotate-text-inside-pdf/)
- [在 C++ 中搜索和提取 PDF 文本 ](/pdf/zh/cpp/search-and-get-text-from-pdf/)
- [在 C++ 中格式化 PDF 文本 ](/pdf/zh/cpp/text-formatting-inside-pdf/)

欲了解更多类型和成员，请参阅 [Aspose.PDF for C++ API reference](https://reference.aspose.com/pdf/cpp/).
