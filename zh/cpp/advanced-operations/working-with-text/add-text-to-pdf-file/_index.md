---
title: 在 C++ 中向 PDF 添加文字
linktitle: 添加文字
type: docs
weight: 10
url: /zh/cpp/add-text-to-pdf-file/
description: 使用 C++ 向 PDF 文档添加文字、段落、超链接、LaTeX 片段，并加载自定义字体。
lastmod: "2026-12-03"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 C++ 示例插入和样式化 PDF 文本
Abstract: 使用 TextFragment、TextParagraph 和 TextBuilder 创建 PDF 文本。示例涵盖字体样式、透明度、渐变、LaTeX 内容、超链接和自定义字体。
---

使用 Aspose.PDF for C++创建文本片段并将其添加到页面段落，或使用 TextBuilder 放置它们。此页面上的示例会创建新文档；它们不会向输入 PDF 文件追加文字。

## 开始之前

使用 Aspose.PDF for C++ 配置项目并在有可用许可证时应用它。代码片段是从提供的示例改编的独立函数：已移除示例项目的头文件和命名空间限定，保留了 PDF 操作。请在每个函数中包含所示的头文件并在应用程序中调用它们。需要的辅助函数已包含在同一代码块中。

将目标 PDF 路径作为 `outputFile` 传递。大多数函数会自行创建文字，不使用 `inputFile`；以下描述了读取文字、图像或字体的例外情况。请确保每个示例中使用的字体均已可用。

此处使用的主要 API 包括 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/), [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/), [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/), [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/), [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/),  [TeXFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/texfragment/), [WebHyperlink](https://reference.aspose.com/pdf/cpp/aspose.pdf/webhyperlink/).

## 基础文字插入

### 添加文本片段

创建一个页面，将 TextFragment 放置在 (100, 600) 位置，将其添加到页面段落中，并保存 PDF。

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并添加页面。
1. 创建一个 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) 并将其位置设置为 (100, 600)。
1. 将该片段添加到页面段落中。
1. 将 PDF 保存到 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTextSimpleCase(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"Hello, Aspose!"));
    textFragment->set_Position(MakeObject<Position>(100, 600));

    page->get_Paragraphs()->Add(textFragment);
    document->Save(outputFile);
}
```

### 添加一个段落

从输入目录读取 lorem.txt，如果缺失则使用回退文本。在使用 TextBuilder 追加段落之前，设置 20 点的首行缩进、段落矩形以及可选连字符。

1. 创建一个包含一页的 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)，并读取 `lorem.txt`，或使用回退文本。
1. 设置段落矩形、20 点的首行缩进以及可选连字符。
1. 将样式化文本作为一行追加，并使用 [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/) 添加段落。
1. 将 PDF 保存到 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextFormattingOptions.h>
#include <Aspose.PDF.Cpp/Text/TextParagraph.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddParagraph(String inputFile, String outputFile)
{
    auto loremPath = System::IO::Path::Combine(inputFile, u"lorem.txt");

    {
        auto document = MakeObject<Document>();
        auto page = document->get_Pages()->Add();

        String text = System::IO::File::Exists(loremPath) ? System::IO::File::ReadAllText(loremPath)
                                                          : String(u"Lorem ipsum sample text not found.");

        auto builder = MakeObject<TextBuilder>(page);
        auto paragraph = MakeObject<TextParagraph>();
        paragraph->set_FirstLineIndent(20);
        paragraph->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(80, 800, 400, 200, true));
        paragraph->get_FormattingOptions()->set_WrapMode(
            TextFormattingOptions::WordWrapMode::DiscretionaryHyphenation);

        auto fragment = MakeObject<TextFragment>(text);
        fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
        fragment->get_TextState()->set_FontSize(12);

        paragraph->AppendLine(fragment);
        builder->AppendParagraph(paragraph);

        document->Save(outputFile);
    }
}
```

### 设置段落缩进

读取提供的名为 inputFile 的文本文件，如果不存在则使用备用文本。在两个独立的段落矩形中比较 20 点的首行缩进与 20 点的后续行缩进。

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)，包含一页，并加载输入文本或使用备用文本。
1. 在独立的矩形中创建两个段落，并向每个段落追加相同样式的文本。
1. 在第一个段落设置 20 点的首行缩进，在第二个段落设置 20 点的后续行缩进，然后使用 [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/) 将它们添加进来。
1. 将 PDF 保存到 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextFormattingOptions.h>
#include <Aspose.PDF.Cpp/Text/TextParagraph.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddParagraphsIndents(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    String text = System::IO::File::Exists(inputFile) ? System::IO::File::ReadAllText(inputFile)
        : String(u"Lorem ipsum sample text not found.");

    auto fragment = MakeObject<TextFragment>(text);
    fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    fragment->get_TextState()->set_FontSize(12);

    auto builder = MakeObject<TextBuilder>(page);
    auto paragraph1 = MakeObject<TextParagraph>();
    paragraph1->set_FirstLineIndent(20);
    paragraph1->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(80, 800, 300, 50, true));
    paragraph1->get_FormattingOptions()->set_WrapMode(TextFormattingOptions::WordWrapMode::ByWords);
    paragraph1->AppendLine(fragment);
    builder->AppendParagraph(paragraph1);

    auto paragraph2 = MakeObject<TextParagraph>();
    paragraph2->set_SubsequentLinesIndent(20);
    paragraph2->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(320, 800, 500, 50, true));
    paragraph2->get_FormattingOptions()->set_WrapMode(TextFormattingOptions::WordWrapMode::ByWords);
    paragraph2->AppendLine(fragment);
    builder->AppendParagraph(paragraph2);

    document->Save(outputFile);
}
```

### 插入换行符

在 TextFragment 中包含换行符，将其追加到坐标为 (100, 600) 的 TextParagraph，并使用 TextBuilder 渲染。

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)，包含一页，并向片段文本中添加换行符。
1. 为片段设置样式并将其追加到位于 (100, 600) 的 [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/)。
1. 使用 [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/) 将段落添加到页面。
1. 将 PDF 保存到 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextParagraph.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddNewLine(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment =
        MakeObject<TextFragment>(String(u"Applicant Name: ") + String(u"\n") + String(u" Joe Smoe"));
    textFragment->get_TextState()->set_FontSize(12);
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment->get_TextState()->set_BackgroundColor(Color::get_LightGray());
    textFragment->get_TextState()->set_ForegroundColor(Color::get_Red());

    auto paragraph = MakeObject<TextParagraph>();
    paragraph->AppendLine(textFragment);
    paragraph->set_Position(MakeObject<Position>(100, 600));

    auto textBuilder = MakeObject<TextBuilder>(page);
    textBuilder->AppendParagraph(paragraph);

    document->Save(outputFile);
}
```

### 检查布局通知

启用通知日志记录，添加四个包含显式换行的文本片段，并在保存 PDF 之前打印第一页的通知。

1. 在新文档上启用通知日志记录并添加页面。
1. 向页面段落中添加四个包含显式换行的片段。
1. 对第 1 页调用 [GetNotifications()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/getnotifications/) 并打印结果。
1. 将 PDF 保存到 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void DetermineLineBreak(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->set_EnableNotificationLogging(true);

    auto page = document->get_Pages()->Add();
    for (int i = 0; i < 4; i++)
    {
        auto text = MakeObject<TextFragment>(
            String(u"Lorem ipsum \r\ndolor sit amet, consectetur adipiscing elit, ") +
            String(u"sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. ") +
            String(u"Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris ") +
            String(u"nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in ") +
            String(u"reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla ") +
            String(u"pariatur. Excepteur sint occaecat cupidatat non proident, sunt in ") +
            String(u"culpa qui officia deserunt mollit anim id est laborum."));
        text->get_TextState()->set_FontSize(20);
        page->get_Paragraphs()->Add(text);
    }

    std::cout << (document->get_Pages()->idx_get(1)->GetNotifications()) << std::endl;
    document->Save(outputFile);
}
```

### 测量文本宽度

比较 Font::MeasureString 与 TextState::MeasureString 在 14 磅下对字符 A 到 z 的测量。此诊断仅在测量结果与检查值不同时写入消息；它不会创建 PDF，也不使用任何文件参数。固定的预期宽度取决于系统上可用的 Arial 字体。

1. 使用 [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/) 查找 Arial，并在 14 磅处配置 [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/)。
1. 使用 [Font::MeasureString()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/font/measurestring/) 和 `TextState::MeasureString()` 测量字符 A 到 z。
1. 将测量结果与示例检查进行比较，并打印任何差异。

```cpp
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <cmath>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void GetTextWidthDynamically(String inputFile, String outputFile)
{
    auto font = FontRepository::FindFont(String(u"Arial"));
    auto textState = MakeObject<TextState>();
    textState->set_Font(font);
    textState->set_FontSize(14);

    if (std::abs(font->MeasureString(String(u"A"), 14) - 9.337) > 0.001)
    {
        std::cout << (String(u"Unexpected font string measure!")) << std::endl;
    }

    if (std::abs(textState->MeasureString(String(u"z")) - 7.0) > 0.001)
    {
        std::cout << (String(u"Unexpected font string measure!")) << std::endl;
    }

    for (char16_t c = u'A'; c <= u'z'; c++)
    {
        double fontMeasure = font->MeasureString(String(c, 1), 14);
        double textStateMeasure = textState->MeasureString(String(c, 1));
        if (std::abs(fontMeasure - textStateMeasure) > 0.001)
        {
            std::cout << (String(u"Font and state string measuring doesn't match!")) << std::endl;
        }
    }
}
```

### 添加文本超链接

从多个 TextSegment 对象构建片段，并仅对标记为 “Link to Aspose” 的段落分配 WebHyperlink。将该段落样式设为蓝色斜体文本。

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)，包含一页，并从多个 [TextSegment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsegment/) 对象构建一个 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)。
1. 将 [WebHyperlink](https://reference.aspose.com/pdf/cpp/aspose.pdf/webhyperlink/) 分配给 “Link to Aspose” 段落，并将其样式设为蓝色斜体。
1. 将该片段添加到页面段落中。
1. 将 PDF 保存到 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/WebHyperlink.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/TextSegmentCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTextWithHyperlink(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto fragment = MakeObject<TextFragment>(String(u"Sample Text Fragment"));
    fragment->get_Segments()->Add(MakeObject<TextSegment>(String(u" ... Text Segment 1...")));

    auto segment = MakeObject<TextSegment>(String(u"Link to Aspose"));
    fragment->get_Segments()->Add(segment);
    segment->set_Hyperlink(MakeObject<WebHyperlink>(String(u"https://products.aspose.com/pdf")));
    segment->get_TextState()->set_ForegroundColor(Color::get_Blue());
    segment->get_TextState()->set_FontStyle(FontStyles::Italic);

    fragment->get_Segments()->Add(MakeObject<TextSegment>(String(u"TextSegment without hyperlink")));

    page->get_Paragraphs()->Add(fragment);
    document->Save(outputFile);
}
```

### 添加右对齐的阿拉伯文文本

添加提供的 Unicode 阿拉伯字符串，使用 14 磅的 Tahoma 字体，并将片段右对齐。使用包含所需阿拉伯字形的字体。

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)，包含一页和一个包含阿拉伯文本的片段。
1. 将字体设置为 14 磅的 Tahoma，并将水平对齐方式设置为 `Right`。
1. 将该片段添加到页面段落中。
1. 将 PDF 保存到 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTextWithRtlText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(
        String(u"\u064a\u0639\u062a\u0628\u0631 \u062e\u0648\u062c\u0627 \u0646\u0635\u0631 "
               u"\u0627\u0644\u062f\u064a\u0646 \u0634\u062e\u0635\u064a\u0629 "
               u"\u0641\u0648\u0644\u0643\u0644\u0648\u0631\u064a\u0629 \u0645\u0646 "
               u"\u0627\u0644\u0634\u0631\u0642 \u0627\u0644\u0625\u0633\u0644\u0627\u0645\u064a "
               u"\u0648\u0628\u0639\u0636 \u0634\u0639\u0648\u0628 \u0627\u0644\u0628\u062d\u0631 "
               u"\u0627\u0644\u0623\u0628\u064a\u0636 \u0627\u0644\u0645\u062a\u0648\u0633\u0637 "
               u"\u200b\u200b\u0648\u0627\u0644\u0628\u0644\u0642\u0627\u0646\u060c \u0648\u0647\u0648 "
               u"\u0628\u0637\u0644 \u0627\u0644\u0642\u0635\u0635 "
               u"\u0648\u0627\u0644\u062d\u0643\u0627\u064a\u0627\u062a "
               u"\u0627\u0644\u0642\u0635\u064a\u0631\u0629 \u0627\u0644\u0641\u0643\u0627\u0647\u064a\u0629 "
               u"\u0648\u0627\u0644\u0633\u0627\u062e\u0631\u0629\u060c "
               u"\u0648\u0623\u062d\u064a\u0627\u0646\u064b\u0627 "
               u"\u0627\u0644\u062d\u0643\u0627\u064a\u0627\u062a \u0627\u0644\u064a\u0648\u0645\u064a\u0629."));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Tahoma")));
    textFragment->get_TextState()->set_FontSize(14);
    textFragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
    textFragment->set_HorizontalAlignment(HorizontalAlignment::Right);

    page->get_Paragraphs()->Add(textFragment);
    document->Save(outputFile);
}
```

## 文本样式

### 为片段和段落设置样式

对问候语应用粗体、斜体、下划线、大小和颜色设置。使用内置的 addSegment 辅助方法构建第二个片段，其中的下标段落各自拥有独立的样式。

1. 创建一个 [page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)，并设置问候片段的字体、大小、颜色和样式。
1. 使用 `addSegment()` 组装一个包含各自样式的下标段的第二个片段。
1. 将两个片段添加到页面段落中。
1. 将 PDF 保存到 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/TextSegmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

static void addSegment(SharedPtr<TextFragment> formula, String text, SharedPtr<TextState> state,
                       SharedPtr<Position> position)
{
    auto segment = MakeObject<TextSegment>(text);
    segment->set_TextState(state);
    segment->set_Position(position);
    formula->get_Segments()->Add(segment);
}

void AddTextWithFontStyling(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto formula = MakeObject<TextFragment>();
    auto textFragment = MakeObject<TextFragment>(String(u"Hello, Aspose!"));
    textFragment->set_Position(MakeObject<Position>(100, 600));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    textFragment->get_TextState()->set_FontSize(14);
    textFragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
    textFragment->get_TextState()->set_FontStyle(FontStyles::Bold | FontStyles::Italic);
    textFragment->get_TextState()->set_Underline(true);
    textFragment->set_HorizontalAlignment(HorizontalAlignment::Left);

    auto textStateLetters = MakeObject<TextState>();
    textStateLetters->set_Font(FontRepository::FindFont(String(u"Arial")));
    textStateLetters->set_FontSize(14);
    textStateLetters->set_ForegroundColor(Color::get_Blue());
    textStateLetters->set_FontStyle(FontStyles::Bold);

    auto textStateIndex = MakeObject<TextState>();
    textStateIndex->set_Font(FontRepository::FindFont(String(u"Arial")));
    textStateIndex->set_FontSize(14);
    textStateIndex->set_ForegroundColor(Color::get_DarkRed());
    textStateIndex->set_Subscript(true);

    auto position = MakeObject<Position>(100, 500);
    addSegment(formula, String(u"S = a"), textStateLetters, position);
    addSegment(formula, String(u"2n"), textStateIndex, position);
    addSegment(formula, String(u" + a"), textStateLetters, position);
    addSegment(formula, String(u"2n+1"), textStateIndex, position);
    addSegment(formula, String(u" + a"), textStateLetters, position);
    addSegment(formula, String(u"2n+2"), textStateIndex, position);
    formula->set_HorizontalAlignment(HorizontalAlignment::Left);

    page->get_Paragraphs()->Add(textFragment);
    page->get_Paragraphs()->Add(formula);
    document->Save(outputFile);
}
```

### 下划线文本

在 Arial 文本片段上设置下划线，将其放置在 (10, 800) 位置，并使用 TextBuilder 追加。

1. 创建一个包含一页和 Arial 文本片段的 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 在片段的文本状态上启用 [Underline](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/set_underline/)，并将片段放置在 (10, 800)。
1. 使用 [TextBuilder::AppendText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/appendtext/) 追加它。
1. 将 PDF 保存到 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddUnderlineText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto textBuilder = MakeObject<TextBuilder>(page);

    auto fragment = MakeObject<TextFragment>(String(u"Hello, ASPOSE.PDF!"));
    fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    fragment->get_TextState()->set_FontSize(10);
    fragment->get_TextState()->set_Underline(true);
    fragment->set_Position(MakeObject<Position>(10, 800));
    textBuilder->AppendText(fragment);

    document->Save(outputFile);
}
```

### 添加透明文本

绘制一个部分透明的填充矩形，并使用 Color::FromArgb 添加具有 30 透明度值的绿色文本。

1. 创建一个页面并添加包含部分透明填充矩形的图形。
1. 使用 [Color::FromArgb()](https://reference.aspose.com/pdf/cpp/aspose.pdf/color/fromargb/) 创建文本片段并将其前景色设置为绿色，透明度值为 30。
1. 将该片段添加到页面段落中。
1. 将 PDF 保存到 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Rectangle.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTextTransparent(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto canvas = MakeObject<Aspose::Pdf::Drawing::Graph>(100.0, 400.0);
    auto rectangle = MakeObject<Aspose::Pdf::Drawing::Rectangle>(100, 100, 400, 400);
    rectangle->get_GraphInfo()->set_FillColor(Color::FromArgb(128, 0xC5, 0xB5, 0xFF));
    canvas->get_Shapes()->Add(rectangle);
    canvas->set_IsChangePosition(false);
    page->get_Paragraphs()->Add(canvas);

    auto text = MakeObject<TextFragment>(String(
        u"This is the transparent text. This is the transparent text. This is the transparent text."));
    text->get_TextState()->set_ForegroundColor(Color::FromArgb(30, 0, 255, 0));
    page->get_Paragraphs()->Add(text);

    document->Save(outputFile);
}
```

### 添加不可见文本

向同一页面添加可见和不可见的片段。第二个片段启用了 Invisible；其文本仍然是 PDF 内容，可通过文本提取找到。

1. 创建一个页面并向其段落添加可见片段。
1. 在第二个片段的文本状态上设置 [Invisible](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/) 并将该片段添加到同一页面。
1. 将 PDF 保存到 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTextInvisible(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto text1 = MakeObject<TextFragment>(
        String(u"This is the visible text. This is the visible text. This is the visible text."));
    page->get_Paragraphs()->Add(text1);

    auto text2 = MakeObject<TextFragment>(
        String(u"This is the invisible text. This is the invisible text. This is the invisible text."));
    text2->get_TextState()->set_Invisible(true);
    page->get_Paragraphs()->Add(text2);

    document->Save(outputFile);
}
```

### 绘制文本边框

设置片段的背景色、前景色和描边颜色，然后启用 DrawTextRectangleBorder 为其文本矩形描边。

1. 在新页面上创建并定位文本片段。
1. 设置其背景色、前景色和描边颜色，然后启用 [DrawTextRectangleBorder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/)。
1. 使用 [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/) 附加片段。
1. 将 PDF 保存到 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTextBorder(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is sample text with border."));
    textFragment->set_Position(MakeObject<Position>(10, 700));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment->get_TextState()->set_FontSize(12);
    textFragment->get_TextState()->set_BackgroundColor(Color::get_LightGray());
    textFragment->get_TextState()->set_ForegroundColor(Color::get_Red());
    textFragment->get_TextState()->set_StrokingColor(Color::get_DarkRed());
    textFragment->get_TextState()->set_DrawTextRectangleBorder(true);

    auto textBuilder = MakeObject<TextBuilder>(page);
    textBuilder->AppendText(textFragment);

    document->Save(outputFile);
}
```

### 划掉文本

在带有浅灰色背景和红色前景的粗体文本片段上启用 StrikeOut，然后使用 TextBuilder 将其放置。

1. 创建一个带有浅灰色背景和红色前景的粗体文本片段。
1. 启用 [StrikeOut](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/) 并设置片段位置。
1. 使用 [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/) 将片段附加到新页面。
1. 将 PDF 保存到 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddStrikeoutText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is sample strikeout text."));
    textFragment->get_TextState()->set_FontSize(12);
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment->get_TextState()->set_BackgroundColor(Color::get_LightGray());
    textFragment->get_TextState()->set_ForegroundColor(Color::get_Red());
    textFragment->get_TextState()->set_StrikeOut(true);
    textFragment->get_TextState()->set_FontStyle(FontStyles::Bold);
    textFragment->set_Position(MakeObject<Position>(100, 600));

    auto textBuilder = MakeObject<TextBuilder>(page);
    textBuilder->AppendText(textFragment);

    document->Save(outputFile);
}
```

## 高级颜色效果

### 应用轴向渐变

为 36 磅标题的前景色分配红到蓝的 GradientAxialShading 图案。

1. 在新页面上创建并定位一个 36 磅标题。
1. 将前景色的图案颜色空间设置为红到蓝的 [GradientAxialShading](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/gradientaxialshading/)，并启用下划线。
1. 将标题添加到页面段落中。
1. 将 PDF 保存到 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/GradientAxialShading.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Drawing;

void ApplyGradientAxialShadingToText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"PDF TITLE"));
    textFragment->set_Position(MakeObject<Position>(100, 600));
    textFragment->get_TextState()->set_FontSize(36);
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial Bold")));
    textFragment->get_TextState()->set_ForegroundColor(MakeObject<Color>());
    textFragment->get_TextState()->get_ForegroundColor()->set_PatternColorSpace(
        MakeObject<GradientAxialShading>(Color::get_Red(), Color::get_Blue()));
    textFragment->get_TextState()->set_Underline(true);

    page->get_Paragraphs()->Add(textFragment);
    document->Save(outputFile);
}
```

### 应用径向渐变

为 36 点标题的前景色分配一个红到蓝的 GradientRadialShading 图案。

1. 在新页面上创建并定位一个 36 磅标题。
1. 将前景色的图案颜色空间设置为红到蓝的 [GradientRadialShading](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/gradientradialshading/)，并启用下划线。
1. 将标题添加到页面段落中。
1. 将 PDF 保存到 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/GradientRadialShading.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Drawing;

void ApplyGradientRadialShadingToText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"PDF TITLE"));
    textFragment->set_Position(MakeObject<Position>(100, 600));
    textFragment->get_TextState()->set_FontSize(36);
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial Bold")));
    textFragment->get_TextState()->set_ForegroundColor(MakeObject<Color>());
    textFragment->get_TextState()->get_ForegroundColor()->set_PatternColorSpace(
        MakeObject<GradientRadialShading>(Color::get_Red(), Color::get_Blue()));
    textFragment->get_TextState()->set_Underline(true);

    page->get_Paragraphs()->Add(textFragment);
    document->Save(outputFile);
}
```

## LaTeX 片段

### 添加 LaTeX 公式

向页面段落添加包含大括号、注释和公式的 TeXFragment。

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并添加页面。
1. 创建一个包含 LaTeX 公式的 [TeXFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/texfragment/)，并将其添加到页面段落中。
1. 将 PDF 保存到 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/TeXFragment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTextLatexFragment(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TeXFragment>(String(
        u"\\underbrace{\\overbrace{a+b}^6 \\cdot \\overbrace{c+d}^7}_\\text{example of text} = 42"));
    page->get_Paragraphs()->Add(textFragment);
    document->Save(outputFile);
}
```

## 自定义字体

### 从文件加载字体

将字体文件路径作为 inputFile 传入。使用 FontRepository::OpenFont 打开它，并将其用于蓝色 24 点斜体问候文字。

1. 使用 [FontRepository::OpenFont()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/openfont/) 打开输入字体文件。
1. 创建页面并在定位的、蓝色、24 点斜体片段上设置已打开的字体。
1. 将该片段添加到页面段落中。
1. 将 PDF 保存到 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void UseCustomFontFromFile(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();

	auto fragment = MakeObject<TextFragment>(String(u"Hello, Aspose!"));
	fragment->set_Position(MakeObject<Position>(100, 600));
	fragment->get_TextState()->set_Font(FontRepository::OpenFont(inputFile));
	fragment->get_TextState()->set_FontSize(24);
	fragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
	fragment->get_TextState()->set_FontStyle(FontStyles::Italic);

	page->get_Paragraphs()->Add(fragment);
	document->Save(outputFile);
}
```

### 从流加载字体

将 OpenType 字体路径作为 inputFile 传入。使用 FontRepository::OpenFont 并指定 FontTypes::OTF 打开其流，启用嵌入，并在新 PDF 中使用该字体。

1. 将输入字体作为流打开，并将其传递给 [FontRepository::OpenFont()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/openfont/)，使用 [FontTypes::OTF](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fonttypes/)。
1. 启用字体嵌入并将字体应用于定位的文本片段。
1. 将片段添加到新页面。
1. 将 PDF 保存到 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/FontTypes.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/file_stream.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void UseCustomFontFromStream(String inputFile, String outputFile)
{

	auto fontStream = System::IO::File::OpenRead(inputFile);
	auto font = FontRepository::OpenFont(fontStream, FontTypes::OTF);
	font->set_IsEmbedded(true);

	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();

	auto fragment = MakeObject<TextFragment>(String(u"Hello, Aspose!"));
	fragment->set_Position(MakeObject<Position>(100, 600));
	fragment->get_TextState()->set_Font(font);
	fragment->get_TextState()->set_FontSize(14);
	fragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
	fragment->get_TextState()->set_FontStyle(FontStyles::Italic);

	page->get_Paragraphs()->Add(fragment);
	document->Save(outputFile);

}
```

## 相关文本主题

- [处理文本 ](/pdf/zh/cpp/working-with-text/)
- [在 C++ 中为 PDF 文本添加工具提示 ](/pdf/zh/cpp/pdf-tooltip/)
- [在 C++ 中使用 FloatingBox 进行 PDF 布局 ](/pdf/zh/cpp/floating-box/)
- [使用 C++ 替换 PDF 中的文本 ](/pdf/zh/cpp/replace-text-in-pdf/)
- [在 C++ 中旋转 PDF 文本 ](/pdf/zh/cpp/rotate-text-inside-pdf/)
- [在 C++ 中搜索并提取 PDF 文本 ](/pdf/zh/cpp/search-and-get-text-from-pdf/)
- [在 C++ 中格式化 PDF 文本 ](/pdf/zh/cpp/text-formatting-inside-pdf/)

有关其他类型和成员，请参阅 [Aspose.PDF for C++ API reference](https://reference.aspose.com/pdf/cpp/).
