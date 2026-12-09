---
title: "格式化 PDF 的 C++ 文本"
linktitle: "文本格式化"
type: docs
weight: 70
url: /zh/cpp/text-formatting-inside-pdf/
description: "使用 C++ 控制 PDF 的文本间距，创建列表，添加脚注和尾注，并配置页面布局与制表符。"
lastmod: "2026-12-09"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中设置 PDF 的间距、列表、注释及页面布局。"
Abstract: "使用 TextState、TextParagraph 及相关布局 API 对文本进行格式化。示例演示了行距与字符间距、文本列表与标记列表、脚注与尾注、行内内容、多栏布局及自定义制表符停止位的设置。"
---

使用 Aspose.PDF for C++ 控制文本间距并创建结构化页面内容。这些示例创建了包含列表、注释及布局设置的新文档。如需字体样式、颜色及边框设置，请参阅文本插入指南。

## 开始之前

配置支持 Aspose.PDF for C++ 的 C++ 项目，并在可用时应用您的许可证。各代码片段为从所提供示例中提取的独立函数：已移除示例项目中的头文件及命名空间限定，而 PDF 操作则予以保留。请包含每个函数所需的头文件，并在您的应用程序中调用该函数。如有需要，辅助函数将包含在同一代码块中。

将目标 PDF 路径作为 `outputFile` 传入。多数函数会自行生成文本，不使用 `inputFile`；而读取文本、图像或字体的例外情况将在下方说明。请确保每个示例所指定的字体均已可用。

此处使用的主要 API 包括 [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/)、[TextFormattingOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textformattingoptions/)、[TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/)、[Note](https://reference.aspose.com/pdf/cpp/aspose.pdf/note/)、[FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/)、[TabStops](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tabstops/)。

## 行距与字符间距

### 设置行距

从输入目录中读取 lorem.txt，若缺失则使用备用文本，并在该片段上设置 12 磅字体大小和 16 的行距值。

1. 创建一页，加载 `lorem.txt`，或使用备用文本。
1. 将该片段的字体大小设为 12 磅，并将其 [LineSpacing](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/) 设为 16。
1. 将该文本片段添加到页面段落中。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void SpecifyLineSpacingSimpleCase(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto loremPath = System::IO::Path::Combine(inputFile, String(u"lorem.txt"));
    String text = System::IO::File::Exists(loremPath) ? System::IO::File::ReadAllText(loremPath)
                                                      : String(u"Lorem ipsum text not found.");

    auto textFragment = MakeObject<TextFragment>(text);
    textFragment->get_TextState()->set_FontSize(12);
    textFragment->get_TextState()->set_LineSpacing(16);
    page->get_Paragraphs()->Add(textFragment);

    document->Save(outputFile);
}
```

### 比较基于字体的行距模式

从 inputDir 中读取 HPSimplified.ttf 字体文件及 lorem.txt，对两个片段分别使用 FontSize 和 FullSize 行距模式；lorem.txt 具有备用文本，但仍需使用字体文件。

1. 创建一页，打开 `HPSimplified.ttf`，并读取 `lorem.txt`，或使用备用文本。
1. 创建两个片段，使用已加载的字体，并将其中一个配置为 `FontSize` 模式，另一个配置为 [FullSize](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textformattingoptions/) 模式。
1. 将这两个片段添加到页面段落中。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontTypes.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextFormattingOptions.h>
#include <system/io/file_stream.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void SpecifyLineSpacingSpecificCase(String inputDir, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto fontFile = System::IO::Path::Combine(inputDir, String(u"HPSimplified.ttf"));
    auto loremPath = System::IO::Path::Combine(inputDir, String(u"lorem.txt"));
    String text = System::IO::File::Exists(loremPath) ? System::IO::File::ReadAllText(loremPath)
                                                      : String(u"Lorem ipsum text not found.");

    {
        auto fontStream = System::IO::File::OpenRead(fontFile);
        auto font = FontRepository::OpenFont(fontStream, FontTypes::TTF);

        auto fragment1 = MakeObject<TextFragment>(text);
        fragment1->get_TextState()->set_Font(font);
        fragment1->get_TextState()->set_FormattingOptions(MakeObject<TextFormattingOptions>());
        fragment1->get_TextState()->get_FormattingOptions()->set_LineSpacing(
            TextFormattingOptions::LineSpacingMode::FontSize);
        page->get_Paragraphs()->Add(fragment1);

        auto fragment2 = MakeObject<TextFragment>(text);
        fragment2->get_TextState()->set_Font(font);
        fragment2->get_TextState()->set_FormattingOptions(MakeObject<TextFormattingOptions>());
        fragment2->get_TextState()->get_FormattingOptions()->set_LineSpacing(
            TextFormattingOptions::LineSpacingMode::FullSize);
        page->get_Paragraphs()->Add(fragment2);
    }

    document->Save(outputFile);
}
```

### 设置片段字符间距

使用随附的 makeCharacterSpacingFragment 辅助函数，添加三个字符间距分别为 2.0、1.0 和 0.75 磅的片段。

1. 创建一个包含一页的 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用 `makeCharacterSpacingFragment()` 创建三个字符间距分别为 2.0、1.0 和 0.75 磅的片段。
1. 将这三个片段全部添加到页面段落中。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

static SharedPtr<TextFragment> makeCharacterSpacingFragment(float spacing)
{
    auto fragment = MakeObject<TextFragment>(String(u"Sample Text with character spacing"));
    fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    fragment->get_TextState()->set_FontSize(14);
    fragment->get_TextState()->set_CharacterSpacing(spacing);
    return fragment;
}

void CharacterSpacingUsingTextFragment(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    page->get_Paragraphs()->Add(makeCharacterSpacingFragment(2.0f));
    page->get_Paragraphs()->Add(makeCharacterSpacingFragment(1.0f));
    page->get_Paragraphs()->Add(makeCharacterSpacingFragment(0.75f));

    document->Save(outputFile);
}
```

### 设置段落内字符间距

将文本片段的字符间距设为 2 磅，将其附加到自动换行的段落矩形中，并使用 TextBuilder 进行渲染。

1. 创建页面，并配置带有 [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/) 的自动换行段落矩形。
1. 将 [CharacterSpacing](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/set_characterspacing/) 设为文本片段的 2 磅间距，并将其作为一行附加到段落中。
1. 使用 [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/) 添加该段落。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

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

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CharacterSpacingUsingTextParagraph(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto builder = MakeObject<TextBuilder>(page);
    auto paragraph = MakeObject<TextParagraph>();
    paragraph->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(100, 700, 500, 750, true));
    paragraph->get_FormattingOptions()->set_WrapMode(TextFormattingOptions::WordWrapMode::ByWords);

    auto fragment = MakeObject<TextFragment>(String(u"Sample Text with character spacing"));
    fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    fragment->get_TextState()->set_FontSize(14);
    fragment->get_TextState()->set_CharacterSpacing(2.0f);

    paragraph->AppendLine(fragment);
    builder->AppendParagraph(paragraph);
    document->Save(outputFile);
}
```

## 创建列表

### 创建编号文本列表

将四个文本项分别以前缀形式标上其从 1 开始的序号，并将它们作为多行文本追加到一个自动换行的 TextParagraph 中。列表标记为纯文本，而非语义化的标签列表元素。

1. 创建一个页面，并配置一个自动换行的 [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/)。
1. 将这四项中的每一项都以前缀形式标上其从 1 开始的序号，并作为单独的行追加。
1. 使用 [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/) 添加该段落。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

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
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateNumberedList(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto items =
        MakeArray<String>({String(u"First item in the list"),
                           String(u"Second item with more text to demonstrate wrapping behavior."),
                           String(u"Third item"), String(u"Fourth item")});

    auto builder = MakeObject<TextBuilder>(page);
    auto paragraph = MakeObject<TextParagraph>();
    paragraph->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(80, 200, 400, 800, true));
    paragraph->get_FormattingOptions()->set_WrapMode(TextFormattingOptions::WordWrapMode::ByWords);

    for (int i = 0; i < items->get_Length(); i++)
    {
        auto fragment =
            MakeObject<TextFragment>(String::Format(u"{0}", i + 1) + String(u". ") + items[i]);
        fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
        fragment->get_TextState()->set_FontSize(12);
        paragraph->AppendLine(fragment);
    }

    builder->AppendParagraph(paragraph);
    document->Save(outputFile);
}
```

### 创建一个项目符号样式的文本列表

将四个项分别以连字符作为前缀，并追加到一个自动换行的 TextParagraph 中。这些标记为纯文字文本。

1. 创建一个页面，并配置一个自动换行的 [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/)。
1. 将以下四项中的每一项前添加一个连字符，并将其作为单独的一行附加。
1. 使用 [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/) 添加该段落。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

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
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateBulletList(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto items =
        MakeArray<String>({String(u"First item in the list"),
                           String(u"Second item with more text to demonstrate wrapping behavior."),
                           String(u"Third item"), String(u"Fourth item")});

    auto builder = MakeObject<TextBuilder>(page);
    auto paragraph = MakeObject<TextParagraph>();
    paragraph->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(80, 200, 400, 800, true));
    paragraph->get_FormattingOptions()->set_WrapMode(TextFormattingOptions::WordWrapMode::ByWords);

    for (auto item : items)
    {
        auto fragment = MakeObject<TextFragment>(String(u"- ") + item);
        fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
        fragment->get_TextState()->set_FontSize(12);
        paragraph->AppendLine(fragment);
    }

    builder->AppendParagraph(paragraph);
    document->Save(outputFile);
}
```

### 创建一个编号的 HTML 列表

使用 HtmlFragment 呈现包含四项的有序列表。

1. 创建一个页面，并构建一个包含四项有序列表的 [HtmlFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlfragment/)。
1. 将该文本片段添加到页面段落中。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <system/string.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/HtmlFragment.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
void CreateNumberedListHtmlVersion(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    String htmlList = String(u"<ol><li>First item in the list</li>") +
                      String(u"<li>Second item with more text to demonstrate wrapping behavior.</li>") +
                      String(u"<li>Third item</li><li>Fourth item</li></ol>");
    page->get_Paragraphs()->Add(MakeObject<HtmlFragment>(htmlList));
    document->Save(outputFile);
}
```

### 创建一个 LaTeX 项目符号列表

使用 TeXFragment 在 LaTeX 的 itemize 环境中渲染四项内容。

1. 创建一个页面，并构建一个 [TeXFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/texfragment/)，在其中的 `itemize` 环境中包含四项内容。
1. 将该文本片段添加到页面段落中。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/TeXFragment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateBulletListLatexVersion(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    String texList =
        String(u"Lists are easy to create: \\begin{itemize}") + String(u"\\item First item") +
        String(u"\\item Second item with more text to demonstrate wrapping behavior.") +
        String(u"\\item Third item") + String(u"\\item Fourth item") + String(u"\\end{itemize}");
    page->get_Paragraphs()->Add(MakeObject<TeXFragment>(texList));
    document->Save(outputFile);
}
```

### 创建带编号的 LaTeX 列表

使用 TeXFragment 渲染 LaTeX enumerate 环境中的四个项目。

1. 创建一个页面，并构建一个 [TeXFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/texfragment/)，在其中的 `enumerate` 环境中包含四项内容。
1. 将该文本片段添加到页面段落中。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/TeXFragment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateNumberedListLatexVersion(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    String texList =
        String(u"Lists are easy to create: \\begin{enumerate}") + String(u"\\item First item") +
        String(u"\\item Second item with more text to demonstrate wrapping behavior.") +
        String(u"\\item Third item") + String(u"\\item Fourth item") + String(u"\\end{enumerate}");
    page->get_Paragraphs()->Add(MakeObject<TeXFragment>(texList));
    document->Save(outputFile);
}
```

## 脚注和文末注

### 添加脚注

通过 FootNote 将注释附加到 TextFragment，然后添加另一个启用 IsInLineParagraph 的片段。

1. 创建一个页面，并通过 [FootNote](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) 将 [Note](https://reference.aspose.com/pdf/cpp/aspose.pdf/note/) 附加到文本片段上。
1. 将该片段添加到页面中，然后在启用 [IsInLineParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf/baseparagraph/) 的情况下添加延续片段。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddFootnote(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is a sample text with a footnote."));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    textFragment->get_TextState()->set_FontSize(14);
    textFragment->set_FootNote(MakeObject<Note>(String(u"This is the footnote content.")));
    page->get_Paragraphs()->Add(textFragment);

    auto inlineText =
        MakeObject<TextFragment>(String(u" This is another text after footnote in the same paragraph."));
    inlineText->set_IsInLineParagraph(true);
    inlineText->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    inlineText->get_TextState()->set_FontSize(14);
    page->get_Paragraphs()->Add(inlineText);

    document->Save(outputFile);
}
```

### 样式化脚注

在将其附加到主片段之前，为该注释单独设置 TextState，采用 Times New Roman 字体、10 号字号、红色前景色及斜体样式。

1. 创建一个页面以及用于主文本的文本片段。
1. 设置注释的 [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) 为 10 号 Times New Roman 字体，文字为红色斜体。
1. 将该注释分配给 [FootNote](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)，并将该片段添加到页面中。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddFootnoteCustomTextStyle(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is a sample text with a footnote."));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    textFragment->get_TextState()->set_FontSize(14);

    auto note = MakeObject<Note>(String(u"This is the footnote content with custom text style."));
    auto noteTextState = MakeObject<TextState>();
    noteTextState->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    noteTextState->set_FontSize(10);
    noteTextState->set_ForegroundColor(Color::get_Red());
    noteTextState->set_FontStyle(FontStyles::Italic);
    note->set_TextState(noteTextState);
    textFragment->set_FootNote(note);

    page->get_Paragraphs()->Add(textFragment);
    document->Save(outputFile);
}
```

### 设置自定义脚注标记

创建一个脚注，并将其文本标记设为三个星号。

1. 创建一个页面，并通过 [FootNote](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) 将 [Note](https://reference.aspose.com/pdf/cpp/aspose.pdf/note/) 附加到主片段上。
1. 将注释的 `Text` 标记设为三个星号，并将文本片段添加到该页面中。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddFootnoteCustomText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is a sample text with a footnote."));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    textFragment->get_TextState()->set_FontSize(14);
    textFragment->set_FootNote(MakeObject<Note>(String(u"This is the footnote content.")));
    textFragment->get_FootNote()->set_Text(String(u"***"));
    page->get_Paragraphs()->Add(textFragment);

    auto anotherText = MakeObject<TextFragment>(String(u" This is another text without footnote."));
    anotherText->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    anotherText->get_TextState()->set_FontSize(14);
    page->get_Paragraphs()->Add(anotherText);

    document->Save(outputFile);
}
```

### 设置脚注分隔符样式

将页面的 NoteLineStyle 设置为红色、2 磅虚线的 GraphInfo，然后添加两个带脚注的片段。

1. 创建一个页面，并配置红色、2 磅虚线的 [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/)。
1. 将线型设置应用于页面的 [NoteLineStyle](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)。
1. 向页面添加两个带脚注的文本片段。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddFootnoteWithCustomLineStyle(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto graphInfo = MakeObject<GraphInfo>();
    graphInfo->set_LineWidth(2);
    graphInfo->set_Color(Color::get_Red());
    graphInfo->set_DashArray(MakeArray<int>({3}));
    graphInfo->set_DashPhase(1);
    page->set_NoteLineStyle(graphInfo);

    auto text1 = MakeObject<TextFragment>(String(u"This is a sample text with a footnote."));
    text1->set_FootNote(MakeObject<Note>(String(u"foot note for text 1")));
    page->get_Paragraphs()->Add(text1);

    auto text2 = MakeObject<TextFragment>(String(u"This is yet another sample text with a footnote."));
    text2->set_FootNote(MakeObject<Note>(String(u"foot note for text 2")));
    page->get_Paragraphs()->Add(text2);

    document->Save(outputFile);
}
```

### 向脚注中添加一张图像和一个表格

从输入目录读取 logo.jpg。使用 20×20 磅的图像、内联文本及两行表格构建脚注 Paragraphs 集合，然后将该脚注附加到一个片段上。

1. 创建一个包含正文文本片段的页面，并准备一个 [Note](https://reference.aspose.com/pdf/cpp/aspose.pdf/note/)。
1. 向笔记的段落中添加一个来自 `logo.jpg` 的 20×20 磅图片、内联文本以及一个两行表格。
1. 通过 [FootNote](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) 将该笔记附加到正文片段上。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddFootnoteWithImageAndTable(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto text = MakeObject<TextFragment>(String(u"This is a sample text with a footnote."));
    page->get_Paragraphs()->Add(text);

    auto note = MakeObject<Note>();

    auto imageNote = MakeObject<Image>();
    imageNote->set_File(System::IO::Path::Combine(inputFile, String(u"logo.jpg")));
    imageNote->set_FixHeight(20);
    imageNote->set_FixWidth(20);
    note->get_Paragraphs()->Add(imageNote);

    auto textNote = MakeObject<TextFragment>(String(u"This is the footnote content."));
    textNote->get_TextState()->set_FontSize(20);
    textNote->set_IsInLineParagraph(true);
    note->get_Paragraphs()->Add(textNote);

    auto table = MakeObject<Table>();
    table->get_Rows()->Add()->get_Cells()->Add(String(u"Cell 1,1"));
    table->get_Rows()->Add()->get_Cells()->Add(String(u"Cell 1,2"));
    note->get_Paragraphs()->Add(table);

    text->set_FootNote(note);
    document->Save(outputFile);
}
```

### 添加尾注

通过尾注（EndNote）附加该笔记，并从输入目录中添加五份 lorem.txt 作为正文内容。本示例需要 lorem.txt。

1. 创建一个页面，并通过 [EndNote](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) 将 [Note](https://reference.aspose.com/pdf/cpp/aspose.pdf/note/) 附加到主片段上。
1. 从输入目录读取 `lorem.txt`，并将其五份副本作为正文文本添加。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddEndnote(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is a sample text with an endnote."));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    textFragment->get_TextState()->set_FontSize(14);
    textFragment->set_EndNote(MakeObject<Note>(String(u"This is the EndNote content.")));
    page->get_Paragraphs()->Add(textFragment);

    String textContent =
        System::IO::File::ReadAllText(System::IO::Path::Combine(inputFile, u"lorem.txt"));
    for (int i = 0; i < 5; i++)
    {
        auto text = MakeObject<TextFragment>(textContent);
        text->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
        text->get_TextState()->set_FontSize(14);
        page->get_Paragraphs()->Add(text);
    }

    document->Save(outputFile);
}
```

### 设置自定义尾注标记

附加一条尾注，将其文本标记设置为三个星号，并从输入目录中添加五份 lorem.txt。

1. 创建一个页面，并通过 [EndNote](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) 将 [Note](https://reference.aspose.com/pdf/cpp/aspose.pdf/note/) 附加到主片段上。
1. 将该注释的 `Text` 标记设置为三个星号。
1. 读取 `lorem.txt` 并将其添加为正文内容，共五份。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddEndnoteCustomText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is a sample text with an endnote."));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    textFragment->get_TextState()->set_FontSize(14);
    textFragment->set_EndNote(MakeObject<Note>(String(u"This is the EndNote content.")));
    textFragment->get_EndNote()->set_Text(String(u"***"));
    page->get_Paragraphs()->Add(textFragment);

    String textContent =
        System::IO::File::ReadAllText(System::IO::Path::Combine(inputFile, u"lorem.txt"));
    for (int i = 0; i < 5; i++)
    {
        auto text = MakeObject<TextFragment>(textContent);
        text->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
        text->get_TextState()->set_FontSize(14);
        page->get_Paragraphs()->Add(text);
    }

    document->Save(outputFile);
}
```

## 布局与页面控制

### 在新页面上开始表格

创建一个五行三列的表格，并在将其添加至页面段落前设置 IsInNewPage 属性为真。

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)，其中包含一页，并配置一个具有三列和单元格边框的表格。
1. 填充五行数据，并为该表格启用 [IsInNewPage](https://reference.aspose.com/pdf/cpp/aspose.pdf/baseparagraph/)。
1. 将该表格添加到页面段落中。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ForceNewPage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto table = MakeObject<Table>();
    table->set_ColumnWidths(String(u"150 150 150"));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All));

    for (int i = 0; i < 5; i++)
    {
        auto row = table->get_Rows()->Add();
        row->get_Cells()->Add(String(u"Row ") + String::Format(u"{0}", i + 1) + String(u" - Col 1"));
        row->get_Cells()->Add(String(u"Row ") + String::Format(u"{0}", i + 1) + String(u" - Col 2"));
        row->get_Cells()->Add(String(u"Row ") + String::Format(u"{0}", i + 1) + String(u" - Col 3"));
    }

    table->set_IsInNewPage(true);
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

### 合并内联文本与图像

从输入目录中读取 logo.jpg。添加一个初始文本片段、一个 30×30 磅的内联图像、一个内联续接片段，以及一个以新段落开头的最终片段。

1. 创建一个页面并添加开头文本片段。
1. 将 `logo.jpg` 作为 30×30 磅的图像加载，并在该图像及其后续文本片段上启用 [IsInLineParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf/baseparagraph/)。
1. 添加该图像及后续文本片段，然后将最终片段作为新段落添加。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void UsingInlineParagraphProperty(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto fragment1 = MakeObject<TextFragment>(String(u"This is the first part of the paragraph. "));
    fragment1->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    fragment1->get_TextState()->set_FontSize(14);
    page->get_Paragraphs()->Add(fragment1);

    auto image = MakeObject<Image>();
    image->set_IsInLineParagraph(true);
    image->set_File(System::IO::Path::Combine(inputFile, String(u"logo.jpg")));
    image->set_FixHeight(30);
    image->set_FixWidth(30);
    page->get_Paragraphs()->Add(image);

    auto fragment2 = MakeObject<TextFragment>(String(u"This is the second part of the same paragraph."));
    fragment2->set_IsInLineParagraph(true);
    fragment2->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    fragment2->get_TextState()->set_FontSize(14);
    page->get_Paragraphs()->Add(fragment2);

    auto fragment3 = MakeObject<TextFragment>(String(u"This is a new paragraph."));
    fragment3->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    fragment3->get_TextState()->set_FontSize(14);
    page->get_Paragraphs()->Add(fragment3);

    document->Save(outputFile);
}
```

### 创建一个两列的 PDF

添加一条水平分隔线和标题，然后将标题说明和五份 lorem.txt 放入一个两列浮动框（FloatingBox）中。使用 230 磅的列宽和 5 磅的列间距。

1. 设置页面边距，添加一个新页面，并插入一条水平分隔线和标题。
1. 配置一个具有两列（每列 230 磅宽，列间距 5 磅）的 [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/)。
1. 将标题及五份 `lorem.txt` 添加至箱中，然后将其添加至页面。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/ColumnInfo.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Line.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/array.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateMultiColumnPdf(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_PageInfo()->get_Margin()->set_Left(40);
    document->get_PageInfo()->get_Margin()->set_Right(40);
    auto page = document->get_Pages()->Add();
    auto rule = MakeObject<Aspose::Pdf::Drawing::Graph>(500.0, 2.0);
    rule->get_Shapes()->Add(MakeObject<Aspose::Pdf::Drawing::Line>(MakeArray<float>({1, 2, 500, 2})));
    page->get_Paragraphs()->Add(rule);
    auto heading = MakeObject<TextFragment>(u"How to Steer Clear of Money Scams");
    heading->get_TextState()->set_Font(FontRepository::FindFont(u"Times New Roman"));
    heading->get_TextState()->set_FontSize(18);
    page->get_Paragraphs()->Add(heading);
    auto box = MakeObject<FloatingBox>();
    box->get_ColumnInfo()->set_ColumnCount(2);
    box->get_ColumnInfo()->set_ColumnSpacing(u"5");
    box->get_ColumnInfo()->set_ColumnWidths(u"230 230");
    auto caption = MakeObject<TextFragment>(u"By A Googler (The Official Google Blog)");
    caption->get_TextState()->set_FontSize(8);
    caption->get_TextState()->set_LineSpacing(2);
    box->get_Paragraphs()->Add(caption);
    auto text = System::IO::File::ReadAllText(System::IO::Path::Combine(inputFile, u"lorem.txt"));
    for (int i = 0; i < 5; ++i) box->get_Paragraphs()->Add(MakeObject<TextFragment>(text));
    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

### 使用自定义制表位对齐文本

使用右对齐、居中对齐和左对齐，配合实线、短横线和点线制表符，分别在 100、200 和 300 磅位置定义制表位。使用 #$TAB 占位符对齐标题与数据文本。

1. 创建页面，并使用 [TabStops](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tabstops/) 在 100、200 和 300 磅位置定义制表位。
1. 分别将制表位设置为右对齐、居中对齐和左对齐，配合实线、短横线和点线制表符。
1. 构建带有制表符停靠位置的页眉和数据片段，并使用 `#$TAB` 对齐文本。
1. 将片段添加到页面段落中。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TabStop.h>
#include <Aspose.PDF.Cpp/Text/TabStops.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/TextSegmentCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CustomTabStops(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto tabStops = MakeObject<TabStops>();
    auto tabStop1 = tabStops->Add(100);
    tabStop1->set_AlignmentType(TabAlignmentType::Right);
    tabStop1->set_LeaderType(TabLeaderType::Solid);

    auto tabStop2 = tabStops->Add(200);
    tabStop2->set_AlignmentType(TabAlignmentType::Center);
    tabStop2->set_LeaderType(TabLeaderType::Dash);

    auto tabStop3 = tabStops->Add(300);
    tabStop3->set_AlignmentType(TabAlignmentType::Left);
    tabStop3->set_LeaderType(TabLeaderType::Dot);

    auto header =
        MakeObject<TextFragment>(String(u"This is an example of forming table with TAB stops"), tabStops);
    auto text0 = MakeObject<TextFragment>(String(u"#$TABHead1 #$TABHead2 #$TABHead3"), tabStops);
    auto text1 = MakeObject<TextFragment>(String(u"#$TABdata11 #$TABdata12 #$TABdata13"), tabStops);

    auto text2 = MakeObject<TextFragment>(String(u"#$TABdata21 "), tabStops);
    text2->get_Segments()->Add(MakeObject<TextSegment>(String(u"#$TAB")));
    text2->get_Segments()->Add(MakeObject<TextSegment>(String(u"data22 ")));
    text2->get_Segments()->Add(MakeObject<TextSegment>(String(u"#$TAB")));
    text2->get_Segments()->Add(MakeObject<TextSegment>(String(u"data23")));

    page->get_Paragraphs()->Add(header);
    page->get_Paragraphs()->Add(text0);
    page->get_Paragraphs()->Add(text1);
    page->get_Paragraphs()->Add(text2);

    document->Save(outputFile);
}
```

## 相关文本主题

- [文本操作](/pdf/zh/cpp/working-with-text/)
- [在 C++ 中向 PDF 添加文本](/pdf/zh/cpp/add-text-to-pdf-file/)
- [在 C++ 的 PDF 文本中添加工具提示](/pdf/zh/cpp/pdf-tooltip/)
- [在 C++ 中使用 FloatingBox 进行 PDF 布局](/pdf/zh/cpp/floating-box/)
- [使用 C++ 在 PDF 中替换文本](/pdf/zh/cpp/replace-text-in-pdf/)
- [使用 C++ 旋转 PDF 文本](/pdf/zh/cpp/rotate-text-inside-pdf/)
- [使用 C++ 搜索并提取 PDF 文本](/pdf/zh/cpp/search-and-get-text-from-pdf/)

有关其他类型和成员，请参阅 [Aspose.PDF C++ API 参考](https://reference.aspose.com/pdf/cpp/)。
