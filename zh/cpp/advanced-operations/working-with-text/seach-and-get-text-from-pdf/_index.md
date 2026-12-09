---
title: "在 C++ 中搜索并提取 PDF 文本"
linktitle: "搜索并获取文本"
type: docs
weight: 60
url: /zh/cpp/search-and-get-text-from-pdf/
description: "在 C++ 中搜索并提取 PDF 文本，检查片段属性，使用正则表达式，并为匹配项添加超链接。"
lastmod: "2026-12-09"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中提取 PDF 文本并检查搜索结果"
Abstract: "对提取的字符串使用 TextAbsorber，对文本片段及其属性使用 TextFragmentAbsorber。示例涵盖页面和区域过滤器、正则表达式、多模式匹配、样式检查、超链接以及页面图像输出。"
---

当需要获取文本字符串时使用 TextAbsorber，当需要单独的匹配项、位置或字体属性时使用 TextFragmentAbsorber。这些示例读取现有的 PDF 文本；它们不会对扫描图像执行 OCR 操作。这些 C++ 示例中的页面索引从 1 开始。

## 开始之前

配置支持 Aspose.PDF for C++ 的 C++ 项目，并在可用时应用您的许可证。各代码片段为从所提供示例中提取的独立函数：已移除示例项目中的头文件及命名空间限定，而 PDF 操作则予以保留。请包含每个函数所需的头文件，并在您的应用程序中调用该函数。如有需要，辅助函数将包含在同一代码块中。

将现有的 PDF 路径作为 `inputFile` 传递。访问第 2 页的示例至少需要两页。仅控制台运行的示例不使用 `outputFile`；超链接示例会写入一个 PDF，而页面渲染示例会写入 PNG 文件。

此处使用的主要 API 包括 [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/)、[TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/)、[TextExtractionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/)、[TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/)、[TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)。

## 提取文本并检查片段

### 从所有页面的指定区域中提取文本

使用纯文本提取方法并设定搜索矩形为 (0, 0, 842, 250)，然后遍历每一页；打印提取得到的字符串；尽管标注为控制台输出，但这并非片段数量。

1. 将 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开，并在 [Pure](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/) 提取模式下创建一个 [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/)。
1. 将提取范围限制为矩形区域 (0, 0, 842, 250)，并遍历所有页面。
1. 打印所提取的文本。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextExtractionOptions.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextAbsorberSearch(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto textExtractionOptions =
        MakeObject<TextExtractionOptions>(TextExtractionOptions::TextFormattingMode::Pure);
    auto textSearchOptions =
        MakeObject<TextSearchOptions>(MakeObject<Aspose::Pdf::Rectangle>(0, 0, 842, 250, true));
    auto absorber = MakeObject<TextAbsorber>(textExtractionOptions, textSearchOptions);

    document->get_Pages()->Accept(absorber);
    std::cout << (String(u"Text fragments found: ") + absorber->get_Text()) << std::endl;
}
```

### 从第 2 页的特定区域提取文本

使用相同的提取设置和矩形区域，但仅访问第 2 页。输入文档必须至少包含两页。

1. 将包含至少两页的 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开，并在 [Pure](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/) 模式下创建一个 [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/)。
1. 将提取范围限制为矩形区域 (0, 0, 842, 250)，并仅访问第 2 页。
1. 打印所提取的文本。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextExtractionOptions.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextAbsorberSearchPage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto textExtractionOptions =
        MakeObject<TextExtractionOptions>(TextExtractionOptions::TextFormattingMode::Pure);
    auto textSearchOptions =
        MakeObject<TextSearchOptions>(MakeObject<Aspose::Pdf::Rectangle>(0, 0, 842, 250, true));
    auto absorber = MakeObject<TextAbsorber>(textExtractionOptions, textSearchOptions);

    document->get_Pages()->idx_get(2)->Accept(absorber);
    std::cout << (String(u"Text fragments found: ") + absorber->get_Text()) << std::endl;
}
```

### 检查文本片段属性

访问所有页面，打印每个片段的文本内容、位置、X 和 Y 缩进、字体名称、字体可访问性与嵌入标志、子集状态、大小以及前景色。

1. 将 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开，并使用 [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) 遍历所有页面。
1. 读取每个片段的文本内容、位置、字体名称及标志、字体大小以及前景色。
1. 打印所收集的属性。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearch(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    document->get_Pages()->Accept(absorber);

	for (auto& fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
        std::cout << (String(u"XIndent: ") + fragment->get_Position()->get_XIndent()) << std::endl;
        std::cout << (String(u"YIndent: ") + fragment->get_Position()->get_YIndent()) << std::endl;
        std::cout << (String(u"Font - Name: ") + fragment->get_TextState()->get_Font()->get_FontName())
                  << std::endl;
        std::cout << (String(u"Font - IsAccessible: ") +
                      fragment->get_TextState()->get_Font()->get_IsAccessible())
                  << std::endl;
        std::cout << (String(u"Font - IsEmbedded: ") +
                      fragment->get_TextState()->get_Font()->get_IsEmbedded())
                  << std::endl;
        std::cout << (String(u"Font - IsSubset: ") +
                      fragment->get_TextState()->get_Font()->get_IsSubset())
                  << std::endl;
        std::cout << (String(u"Font Size: ") + fragment->get_TextState()->get_FontSize()) << std::endl;
        std::cout << (String(u"Foreground Color: ") + fragment->get_TextState()->get_ForegroundColor())
                  << std::endl;
    }
}
```

### 在第 2 页查找一个短语

在第 2 页搜索“鲸鱼”并打印每个结果的文本及其位置。

1. 打开一个包含至少两页的 PDF，将其作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开，并为 `whale` 创建一个 [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/)。
1. 访问第 2 页并打印每个匹配项的文本及其位置。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchPage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(String(u"whale"));
    document->get_Pages()->idx_get(2)->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

### 跨多次访问复用一个吸收器

在第 1 页搜索“鲸鱼”并打印累积结果。然后使用同一个吸收器访问第 2 页及整个文档，再次打印结果。重复访问可能累积重复匹配结果；这并非按页去重后的报告。

1. 将 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开，并将吸收器短语设置为 `whale`。
1. 访问第 1 页并打印其匹配项。
1. 重复使用同一吸收器访问第 2 页，然后访问整个文档。
1. 打印累积的匹配项，包括任何重复项。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSequentialSearch(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->set_Phrase(String(u"whale"));

    document->get_Pages()->idx_get(1)->Accept(absorber);
    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Page: ") + fragment->get_Page()->get_Number()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }

    std::cout << (String(u"--")) << std::endl;

    document->get_Pages()->idx_get(2)->Accept(absorber);
    absorber->Visit(document);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Page: ") + fragment->get_Page()->get_Number()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

## 搜索短语和模式

### 在页面区域中查找短语

在第 2 页的区域(0, 0, 842, 250)内搜索“elephant”，并打印每个匹配项及其位置。

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开 PDF，并在区域(0, 0, 842, 250)内为 `elephant` 配置 [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/)。
1. 访问第 2 页，并打印每个匹配项及其位置。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchPhrase(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(
        String(u"elephant"),
        MakeObject<TextSearchOptions>(MakeObject<Aspose::Pdf::Rectangle>(0, 0, 842, 250, true)));

    document->get_Pages()->idx_get(2)->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

### 使用正则表达式进行搜索

在第 2 页中，启用正则表达式搜索，使用模式\d++\.\d++ 搜索十进制数字。

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开 PDF，并启用正则表达式搜索，配置包含十进制数字模式 `\d+\.\d+` 的 [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/)。
1. 访问第 2 页，并打印每个匹配项及其位置。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>
#include <system/text/regularexpressions/regex.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchRegex(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(
        MakeObject<System::Text::RegularExpressions::Regex>(String(u"\\d+\\.\\d+")),
        MakeObject<TextSearchOptions>(true));

    document->get_Pages()->idx_get(2)->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

### 搜索多个模式

使用独立的鲸鱼和大象正则表达式搜索每一页。从 RegexResults 中读取每个模式的结果集合，并打印片段文本及其位置。

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开 PDF，并为 `whale` 和 `elephant` 创建具有各自独立正则表达式的吸收器。
1. 访问所有页面，并从 [RegexResults](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) 中获取每个模式的匹配结果。
1. 打印每个匹配项的文本及其位置。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>
#include <system/array.h>
#include <system/collections/dictionary.h>
#include <system/text/regularexpressions/regex.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchListOfPhrases(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto patterns = MakeArray<SharedPtr<System::Text::RegularExpressions::Regex>>(
        {MakeObject<System::Text::RegularExpressions::Regex>(String(u"whale")),
         MakeObject<System::Text::RegularExpressions::Regex>(String(u"elephant"))});
    auto absorber = MakeObject<TextFragmentAbsorber>(patterns, MakeObject<TextSearchOptions>(true));
    document->get_Pages()->Accept(absorber);

    for (auto fragments : absorber->get_RegexResults()->get_Values())
    {
        for (auto fragment : fragments)
        {
            std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
            std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
        }
    }
}
```

## 使用并检查搜索结果

### 将匹配的单词转换为超链接

在第 1 页中搜索“whale”或“elephant”，将每个匹配项以蓝色下划线样式显示，并根据匹配单词为其分配一个 Wikipedia Web 超链接。保存修改后的 PDF。

1. 将 PDF 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开，并使用正则表达式在第 1 页中搜索 `whale` 或 `elephant`。
1. 将每个匹配的片段设置为蓝色并添加下划线。
1. 为匹配单词的 Wikipedia 文章分配一个 [WebHyperlink](https://reference.aspose.com/pdf/cpp/aspose.pdf/webhyperlink/)。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/WebHyperlink.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchAndAddHyperlink(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(String(u"whale|elephant"));
    absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(true));
    absorber->Visit(document->get_Pages()->idx_get(1));

    for (auto fragment : absorber->get_TextFragments())
    {
        fragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
        fragment->get_TextState()->set_Underline(true);
        fragment->set_Hyperlink(
            MakeObject<WebHyperlink>(String(u"https://en.wikipedia.org/wiki/") + fragment->get_Text()));
    }

    document->Save(outputFile);
}
```

### 检查粗体和不可见片段

访问第 1 页，打印字体样式等于粗体（Bold）的片段，以及启用了“不可见”（Invisible）的片段。等值检查针对的是精确的 Bold 值，而非包含粗体标志的所有组合。

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开 PDF，并从第 1 页采集文本片段。
1. 打印字体样式等于 `Bold` 的文本片段内容。
1. 独立检查 [Invisible](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/) 标志，并打印被标记为不可见的文本片段内容。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchStyledText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(true));
    absorber->Visit(document->get_Pages()->idx_get(1));

    for (auto fragment : absorber->get_TextFragments())
    {
        if (fragment->get_TextState()->get_FontStyle() == FontStyles::Bold)
        {
            std::cout << (String(u"Bold: ") + fragment->get_Text()) << std::endl;
        }
        if (fragment->get_TextState()->get_Invisible())
        {
            std::cout << (String(u"Invisible: ") + fragment->get_Text()) << std::endl;
        }
    }
}
```

### 渲染页面并报告文本坐标

在每页中搜索非空白字符段落，以 150 DPI 将每页渲染为 PNG 图像，并打印片段及页面上边界 Y 坐标。请传入以 .png 结尾的 outputFile 参数，以便将页码插入各输出文件名中。所提供的实现方案不会绘制高亮标注，也不会保存高亮的 PDF。

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开 PDF，并配置一个正则表达式提取器以匹配非空白字符序列。
1. 遍历每一页，使用 [PngDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/pngdevice/) 将其渲染为分辨率为 150 DPI 的编号 PNG 图像。
1. 打印每个匹配片段的上边缘 Y 坐标以及页面的上边缘 Y 坐标。

```cpp
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>
#include <system/io/file.h>
#include <system/io/memory_stream.h>
#include <system/text/regularexpressions/regex.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Devices;

void TextFragmentAbsorberSearchAndHighlight(String inputFile, String outputFile)
{
    int resolution = 150;
    auto pngDevice = MakeObject<PngDevice>(MakeObject<Resolution>(resolution, resolution));

    {
        auto document = MakeObject<Document>(inputFile);
        auto absorber = MakeObject<TextFragmentAbsorber>(
            MakeObject<System::Text::RegularExpressions::Regex>(String(u"[\\S]+")));
        absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(true));

        for (int pageNumber = 1; pageNumber <= document->get_Pages()->get_Count(); pageNumber++)
        {
            auto page = document->get_Pages()->idx_get(pageNumber);
            page->Accept(absorber);

            {
                auto stream = MakeObject<System::IO::MemoryStream>();
                pngDevice->Process(page, stream);
                auto output = outputFile.Replace(u".png", String::Format(u"_{0}.png", page->get_Number()));
                System::IO::File::WriteAllBytes(output, stream->ToArray());
            }

            for (auto textFragment : absorber->get_TextFragments())
            {
                auto pageRect = page->GetPageRect(true);
                std::cout << (String(u"TextFragment = ") + textFragment->get_Text() +
                              String(u" Page URY = ") + pageRect->get_URY() +
                              String(u" TextFragment URY = ") + textFragment->get_Rectangle()->get_URY())
                          << std::endl;
            }
        }
    }
}
```

## 相关文本主题

- [文本操作](/pdf/zh/cpp/working-with-text/)
- [在 C++ 中向 PDF 添加文本](/pdf/zh/cpp/add-text-to-pdf-file/)
- [在 C++ 的 PDF 文本中添加工具提示](/pdf/zh/cpp/pdf-tooltip/)
- [在 C++ 中使用 FloatingBox 进行 PDF 布局](/pdf/zh/cpp/floating-box/)
- [使用 C++ 在 PDF 中替换文本](/pdf/zh/cpp/replace-text-in-pdf/)
- [使用 C++ 旋转 PDF 文本](/pdf/zh/cpp/rotate-text-inside-pdf/)
- [使用 C++ 格式化 PDF 文本](/pdf/zh/cpp/text-formatting-inside-pdf/)

有关其他类型和成员，请参阅 [Aspose.PDF C++ API 参考](https://reference.aspose.com/pdf/cpp/)。
