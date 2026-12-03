---
title: 在 C++ 中向 PDF 文本添加工具提示
linktitle: PDF 工具提示
type: docs
weight: 20
url: /zh/cpp/pdf-tooltip/
description: 使用 C++ 表单字段和操作，为搜索到的 PDF 文本添加工具提示，并在悬停时显示隐藏的文本字段。
lastmod: "2026-12-03"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中创建 PDF 文本工具提示和悬停字段
Abstract: 使用文本搜索结果在 PDF 文本上定位交互式表单字段。示例设置按钮工具提示，并将显示和隐藏动作附加到只读文本字段。
---

创建在匹配文本上放置表单字段的 PDF 文本工具提示。这些示例生成一个单页 PDF，保存并重新打开以获取文本边界，然后添加交互式字段。工具提示和悬停行为取决于 PDF 查看器是否支持表单字段和操作。

## 开始之前

使用 Aspose.PDF for C++ 配置项目，并在可用时应用许可证。代码片段是从提供的示例中改编的独立函数：已移除示例项目的头文件和命名空间限定，同时保留了 PDF 操作。请在每个函数中包含所示的头文件并在你的应用程序中调用它们。需要时，帮助函数已包含在同一代码块中。

将目标 PDF 路径作为 `outputFile` 传入。大多数函数会自行创建文本，不使用 `inputFile`；下面描述了读取文本、图像或字体的例外情况。请确保每个示例中使用的字体可用。

这里使用的主要 API 包括 [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/), [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/), [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/), [HideAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/hideaction/).

## 文本工具提示

### 为搜索到的文本添加工具提示

在所有页面上搜索生成的文本，并在匹配的矩形上创建 ButtonField 对象。将 AlternateName 设置为短或长的工具提示文本，并将这些字段添加到第 1 页，这是本示例唯一创建的页面。

1. 创建并保存一个包含要搜索短语的单页 PDF。
1. 重新打开 PDF 并使用 [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) 在文档中查找这两个短语。
1. 在每个匹配项上创建一个 [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/)，将其 `AlternateName` 设置为工具提示文本，并将这些字段添加到第 1 页。
1. 将 PDF 保存到 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Forms;

void AddToolTipToSearchedText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add()->get_Paragraphs()->Add(
        MakeObject<TextFragment>(String(u"Move the mouse cursor here to display a tooltip")));
    document->get_Pages()->idx_get(1)->get_Paragraphs()->Add(
        MakeObject<TextFragment>(String(u"Move the mouse cursor here to display a very long tooltip")));
    document->Save(outputFile);
    document->Dispose();

    document = MakeObject<Document>(outputFile);
    auto absorber =
        MakeObject<TextFragmentAbsorber>(String(u"Move the mouse cursor here to display a tooltip"));
    document->get_Pages()->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        auto field = MakeObject<ButtonField>(fragment->get_Page(), fragment->get_Rectangle());
        field->set_AlternateName(String(u"Tooltip for text."));
        document->get_Form()->Add(field, 1);
    }

    absorber = MakeObject<TextFragmentAbsorber>(
        String(u"Move the mouse cursor here to display a very long tooltip"));
    document->get_Pages()->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        auto field = MakeObject<ButtonField>(fragment->get_Page(), fragment->get_Rectangle());
        field->set_AlternateName(String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit,") +
                                 String(u" sed do eiusmod tempor incididunt ut labore et dolore magna") +
                                 String(u" aliqua. Ut enim ad minim veniam, quis nostrud exercitation") +
                                 String(u" ullamco laboris nisi ut aliquip ex ea commodo consequat.") +
                                 String(u" Duis aute irure dolor in reprehenderit in voluptate velit") +
                                 String(u" esse cillum dolore eu fugiat nulla pariatur. Excepteur sint") +
                                 String(u" occaecat cupidatat non proident, sunt in culpa qui officia") +
                                 String(u" deserunt mollit anim id est laborum."));
        document->get_Form()->Add(field, 1);
    }

    document->Save(outputFile);
    document->Dispose();
}
```

### 在悬停时显示隐藏的文本块

搜索生成的短语，并将其第一次匹配用作触发矩形。在第 1 页的 (100, 700, 220, 740) 位置添加一个隐藏的只读 TextBoxField，然后将 HideAction 对象附加到按钮的 OnEnter 和 OnExit 事件，以显示和隐藏该字段。

1. 创建并保存一个包含触发短语的单页 PDF。
1. 重新打开 PDF，使用 [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/), 搜索该短语，并将第一次匹配用作触发矩形。
1. 在第 1 页添加一个隐藏的只读 [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/)，并在匹配处放置一个 [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/)。
1. 将 [HideAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/hideaction/) 对象附加到按钮的 `OnEnter` 和 `OnExit` 事件，以显示和隐藏文本框。
1. 将 PDF 保存到 `outputFile`，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).。

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Border.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Characteristics.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DefaultAppearance.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/TextBoxField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/HideAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <drawing/color.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Annotations;
using Aspose::Pdf::Color;

void CreateHiddenTextBlock(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add()->get_Paragraphs()->Add(
        MakeObject<TextFragment>(String(u"Move the mouse cursor here to display floating text")));
    document->Save(outputFile);

    document->Dispose();

    document = MakeObject<Document>(outputFile);
    auto absorber =
        MakeObject<TextFragmentAbsorber>(String(u"Move the mouse cursor here to display floating text"));
    document->get_Pages()->Accept(absorber);
    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);

    auto floatingField = MakeObject<TextBoxField>(
        fragment->get_Page(), MakeObject<Aspose::Pdf::Rectangle>(100.0, 700.0, 220.0, 740.0, false));
    floatingField->set_Value(String(u"This is the \"floating text field\"."));
    floatingField->set_ReadOnly(true);
    floatingField->set_Flags(floatingField->get_Flags() | AnnotationFlags::Hidden);
    floatingField->set_PartialName(String(u"FloatingField_1"));
    floatingField->set_DefaultAppearance(
        MakeObject<DefaultAppearance>(String(u"Helv"), 10, System::Drawing::Color::get_Blue()));
    floatingField->get_Characteristics()->set_Background(System::Drawing::Color::get_Cyan());
    floatingField->get_Characteristics()->set_Border(System::Drawing::Color::get_Blue());
    floatingField->set_Border(MakeObject<Border>(floatingField));
    floatingField->get_Border()->set_Width(1);
    floatingField->set_Multiline(true);

    document->get_Form()->Add(floatingField, 1);

    auto buttonField = MakeObject<ButtonField>(fragment->get_Page(), fragment->get_Rectangle());
    buttonField->get_Actions()->set_OnEnter(MakeObject<HideAction>(floatingField, false));
    buttonField->get_Actions()->set_OnExit(MakeObject<HideAction>(floatingField));

    document->get_Form()->Add(buttonField, 1);
    document->Save(outputFile);
    document->Dispose();
}
```

## 相关文本主题

- [处理文本 ](/pdf/zh/cpp/working-with-text/)
- [在 C++ 中向 PDF 添加文本 ](/pdf/zh/cpp/add-text-to-pdf-file/)
- [在 C++ 中使用 FloatingBox 进行 PDF 布局 ](/pdf/zh/cpp/floating-box/)
- [使用 C++ 替换 PDF 中的文本 ](/pdf/zh/cpp/replace-text-in-pdf/)
- [在 C++ 中旋转 PDF 文本 ](/pdf/zh/cpp/rotate-text-inside-pdf/)
- [在 C++ 中搜索并提取 PDF 文本 ](/pdf/zh/cpp/search-and-get-text-from-pdf/)
- [在 C++ 中格式化 PDF 文本 ](/pdf/zh/cpp/text-formatting-inside-pdf/)

有关其他类型和成员，请参阅 [Aspose.PDF for C++ API reference](https://reference.aspose.com/pdf/cpp/).
