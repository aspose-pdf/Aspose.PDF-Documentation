---
title: 在 C++ 中旋转 PDF 文本
linktitle: 旋转文本
type: docs
weight: 50
url: /zh/cpp/rotate-text-inside-pdf/
description: 使用 TextBuilder 和页面段落在 C++ 中旋转单个 PDF 文本片段和整段文本。
lastmod: "2026-12-03"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中控制 PDF 文本片段和段落的旋转
Abstract: 使用 TextFragmentState 和 TextParagraph 创建旋转的 PDF 文本。比较已定位的片段、单独旋转的段落行、页面段落流以及完整多行段落的旋转。
---

通过片段的 TextState 应用旋转或旋转完整的 TextParagraph。这些示例生成带有旋转文本的新文档；它们不会旋转输入 PDF 中已有的文本。

## 开始之前

使用 Aspose.PDF for C++ 配置项目，并在有可用许可证时应用它。代码片段是从提供的示例中改编的独立函数：已删除示例项目的头文件和命名空间限定，而 PDF 操作得以保留。请在每个函数中包含所示的头文件并从您的应用程序调用它。如有需要，帮助函数已包含在同一块中。

将目标 PDF 路径作为 `outputFile` 传入。大多数函数会自行创建文本，不使用 `inputFile`；读取文本、图像或字体的例外情况在下文中描述。确保每个示例中使用的字体可用。

此处使用的主要 API 包括 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/), [TextFragmentState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/), [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/), [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/).

## 旋转文本片段

### 使用 TextBuilder 旋转已定位的片段

在不同的水平位置创建三个片段。保持第一个不旋转，对后两个分别旋转 45 度和 90 度，然后使用 TextBuilder 追加每个片段。

1. 创建一个页面并设置三个文本片段的位置和字体。
1. 保持第一个片段不旋转，并将其他片段的旋转角度设置为 45 度和 90 度。
1. 使用 [TextBuilder::AppendText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/appendtext/) 追加每个片段。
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

void RotateTextInsidePdf1(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment1 = MakeObject<TextFragment>(String(u"main text"));
    textFragment1->set_Position(MakeObject<Position>(100, 600));
    textFragment1->get_TextState()->set_FontSize(12);
    textFragment1->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));

    auto textFragment2 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment2->set_Position(MakeObject<Position>(200, 600));
    textFragment2->get_TextState()->set_FontSize(12);
    textFragment2->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment2->get_TextState()->set_Rotation(45);

    auto textFragment3 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment3->set_Position(MakeObject<Position>(300, 600));
    textFragment3->get_TextState()->set_FontSize(12);
    textFragment3->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment3->get_TextState()->set_Rotation(90);

    auto builder = MakeObject<TextBuilder>(page);
    builder->AppendText(textFragment1);
    builder->AppendText(textFragment2);
    builder->AppendText(textFragment3);

    document->Save(outputFile);
}
```

### 旋转单独的段落行

在 (200, 600) 处将三个片段追加到一个段落。将第一个片段旋转 45 度，第三个片段旋转 -45 度，同时保持中间片段不旋转。

1. 创建一个页面并在 (200, 600) 处放置一个 [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/)。
1. 将第一个和第三个片段分别旋转 45 度和-45 度，并保持中间片段不旋转。
1. 将这三个片段作为行追加，并使用 [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/) 添加段落。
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
#include <Aspose.PDF.Cpp/Text/TextParagraph.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RotateTextInsidePdf2(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto paragraph = MakeObject<TextParagraph>();
    paragraph->set_Position(MakeObject<Position>(200, 600));

    auto textFragment1 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment1->get_TextState()->set_FontSize(12);
    textFragment1->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment1->get_TextState()->set_Rotation(45);

    auto textFragment2 = MakeObject<TextFragment>(String(u"main text"));
    textFragment2->get_TextState()->set_FontSize(12);
    textFragment2->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));

    auto textFragment3 = MakeObject<TextFragment>(String(u"another rotated text"));
    textFragment3->get_TextState()->set_FontSize(12);
    textFragment3->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment3->get_TextState()->set_Rotation(-45);

    paragraph->AppendLine(textFragment1);
    paragraph->AppendLine(textFragment2);
    paragraph->AppendLine(textFragment3);

    auto textBuilder = MakeObject<TextBuilder>(page);
    textBuilder->AppendParagraph(paragraph);

    document->Save(outputFile);
}
```

### 在页面段落流中旋转片段

将三个片段直接添加到页面段落中。保持第一个不旋转，对另外两个设置 315 度和 270 度的旋转。

1. 创建一个 [page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) 并为三个文本片段设置样式。
1. 保持第一个片段不旋转，并将其他片段的旋转角度设置为 315 度和 270 度。
1. 将片段直接添加到页面段落中。
1. 将 PDF 保存至 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).。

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

void RotateTextInsidePdf3(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment1 = MakeObject<TextFragment>(String(u"main text"));
    textFragment1->get_TextState()->set_FontSize(12);
    textFragment1->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));

    auto textFragment2 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment2->get_TextState()->set_FontSize(12);
    textFragment2->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment2->get_TextState()->set_Rotation(315);

    auto textFragment3 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment3->get_TextState()->set_FontSize(12);
    textFragment3->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment3->get_TextState()->set_Rotation(270);

    page->get_Paragraphs()->Add(textFragment1);
    page->get_Paragraphs()->Add(textFragment2);
    page->get_Paragraphs()->Add(textFragment3);

    document->Save(outputFile);
}
```

## 旋转整个段落

### 旋转多行段落

使用内置的 rotatedLine 辅助函数为每个段落创建三条样式化的线。绘制四个段落，位置在 (200, 600)，旋转角度分别为 45、135、225 和 315 度。

1. 创建一个页面，并使用 `rotatedLine()` 构建样式化的文本片段。
1. 在 (200, 600) 创建四个段落，旋转角度分别为 45、135、225 和 315 度。
1. 向每个段落追加三行，并使用 [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/) 添加这些段落。
1. 将 PDF 保存至 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).。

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

static SharedPtr<TextFragment> rotatedLine(String text, bool underline)
{
    auto fragment = MakeObject<TextFragment>(text);
    fragment->get_TextState()->set_FontSize(12);
    fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    fragment->get_TextState()->set_BackgroundColor(Color::get_LightGray());
    fragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
    fragment->get_TextState()->set_Underline(underline);
    return fragment;
}

void RotateTextInsidePdf4(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    for (int i = 0; i < 4; i++)
    {
        auto paragraph = MakeObject<TextParagraph>();
        paragraph->set_Position(MakeObject<Position>(200, 600));
        paragraph->set_Rotation(i * 90 + 45);

        auto textFragment1 = rotatedLine(String(u"Paragraph Text"), false);
        auto textFragment2 = rotatedLine(String(u"Second line of text"), false);
        auto textFragment3 = rotatedLine(String(u"And some more text..."), true);

        paragraph->AppendLine(textFragment1);
        paragraph->AppendLine(textFragment2);
        paragraph->AppendLine(textFragment3);

        auto builder = MakeObject<TextBuilder>(page);
        builder->AppendParagraph(paragraph);
    }

    document->Save(outputFile);
}
```

## 相关文本主题

- [处理文本 ](/pdf/zh/cpp/working-with-text/)
- [在 C++ 中向 PDF 添加文本 ](/pdf/zh/cpp/add-text-to-pdf-file/)
- [在 C++ 中为 PDF 文本添加工具提示 ](/pdf/zh/cpp/pdf-tooltip/)
- [在 C++ 中使用 FloatingBox 进行 PDF 布局 ](/pdf/zh/cpp/floating-box/)
- [使用 C++ 替换 PDF 中的文本 ](/pdf/zh/cpp/replace-text-in-pdf/)
- [在 C++ 中搜索并提取 PDF 文本 ](/pdf/zh/cpp/search-and-get-text-from-pdf/)
- [在 C++ 中格式化 PDF 文本 ](/pdf/zh/cpp/text-formatting-inside-pdf/)

有关其他类型和成员，请参阅 [Aspose.PDF for C++ API reference](https://reference.aspose.com/pdf/cpp/).
