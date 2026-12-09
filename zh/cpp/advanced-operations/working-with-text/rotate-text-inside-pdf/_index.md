---
title: "在 C++ 中旋转 PDF 文本"
linktitle: "旋转文本"
type: docs
weight: 50
url: /zh/cpp/rotate-text-inside-pdf/
description: "使用 TextBuilder 和页面段落在 C++ 中旋转单个 PDF 文本片段及整段文字。"
lastmod: "2026-12-09"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中控制 PDF 文本片段与段落的旋转。"
Abstract: "创建旋转后的 PDF 文本，使用 TextFragmentState 和 TextParagraph 实现；比较定位片段、单独旋转的段落行、页面段落流，以及完整多行段落的旋转效果。"
---

通过其 TextState 对片段应用旋转，或旋转完整的 TextParagraph；这些示例生成包含旋转文本的新文档，而非旋转输入 PDF 中已有的文本。

## 开始之前

配置支持 Aspose.PDF for C++ 的 C++ 项目，并在可用时应用您的许可证。各代码片段为从所提供示例中提取的独立函数：已移除示例项目中的头文件及命名空间限定，而 PDF 操作则予以保留。请包含每个函数所需的头文件，并在您的应用程序中调用该函数。如有需要，辅助函数将包含在同一代码块中。

将目标 PDF 路径作为 `outputFile` 传入。多数函数会自行生成文本，不使用 `inputFile`；而读取文本、图像或字体的例外情况将在下方说明。请确保每个示例所指定的字体均已可用。

此处使用的主要 API 包括 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)、[TextFragmentState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/)、[TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/)、[TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/)。

## 旋转文本片段

### 使用 TextBuilder 旋转定位片段

创建三个位于不同水平位置的片段；保持第一个不旋转，将后两个分别旋转 45 度和 90 度，然后使用 TextBuilder 逐一追加。

1. 创建一个页面，并设置三个文本片段的位置和字体。
1. 保持第一个文本片段不旋转，将其余两个文本片段的旋转角度分别设置为 45 度和 90 度。
1. 将每个文本片段后附加 [TextBuilder::AppendText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/appendtext/)。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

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

在坐标(200, 600)处向段落追加三个文本片段，其中第一个文本片段旋转 45 度，第三个文本片段旋转-45 度，中间的文本片段保持不旋转。

1. 创建一个页面，并在坐标 (200, 600) 处放置一个 [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/)。
1. 将第一个和第三个片段分别旋转 45 度和-45 度，中间片段保持不旋转。
1. 将这三个片段作为行追加，并添加包含 [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/) 的段落。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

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

直接向页面段落添加三个片段。第一个保持不旋转，其余两个分别设置旋转角度为 315 度和 270 度。

1. 创建一个 [page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) 并为三个文本片段设置样式。
1. 保持第一个片段不旋转，将其他两个的旋转角度分别设置为 315 度和 270 度。
1. 将各段落片段直接添加到页面段落中。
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

使用包含的 rotatedLine 辅助函数为每段创建三条带样式的行。在坐标 (200, 600) 处绘制四段文本，分别旋转 45°、135°、225° 和 315°。

1. 创建一个页面，并使用 `rotatedLine()` 构建带样式的文本片段。
1. 在坐标 (200, 600) 处创建四个段落，旋转角度分别为 45、135、225 和 315 度。
1. 向每个段落追加三条线，并使用 [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/) 添加这些段落。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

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

- [文本操作](/pdf/zh/cpp/working-with-text/)
- [在 C++ 中向 PDF 添加文本](/pdf/zh/cpp/add-text-to-pdf-file/)
- [在 C++ 的 PDF 文本中添加工具提示](/pdf/zh/cpp/pdf-tooltip/)
- [在 C++ 中使用 FloatingBox 进行 PDF 布局](/pdf/zh/cpp/floating-box/)
- [使用 C++ 在 PDF 中替换文本](/pdf/zh/cpp/replace-text-in-pdf/)
- [使用 C++ 搜索并提取 PDF 文本](/pdf/zh/cpp/search-and-get-text-from-pdf/)
- [使用 C++ 格式化 PDF 文本](/pdf/zh/cpp/text-formatting-inside-pdf/)

有关其他类型和成员，请参阅 [Aspose.PDF C++ API 参考](https://reference.aspose.com/pdf/cpp/)。
