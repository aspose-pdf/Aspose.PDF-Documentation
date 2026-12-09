---
title: "为 C++ 中的 PDF 文本添加工具提示"
linktitle: "PDF 工具提示"
type: docs
weight: 20
url: /zh/cpp/pdf-tooltip/
description: "使用 C++ 表单字段和操作，为搜索到的 PDF 文本添加工具提示，并在悬停时显示隐藏的文本字段。"
lastmod: "2026-12-09"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中创建 PDF 文本工具提示和悬停字段"
Abstract: "利用文本搜索结果将交互式表单字段定位至 PDF 文本之上。示例中设置了按钮工具提示，并为只读文本字段附加了显示与隐藏操作。"
---

创建位于匹配文本之上的 PDF 文本工具提示。这些示例生成一个单页 PDF，保存并重新打开以获取文本边界，随后添加交互式字段。工具提示与悬停行为取决于 PDF 阅读器对表单字段及操作的支持情况。

## 开始之前

配置支持 Aspose.PDF for C++ 的 C++ 项目，并在可用时应用您的许可证。各代码片段为从所提供示例中提取的独立函数：已移除示例项目中的头文件及命名空间限定，而 PDF 操作则予以保留。请包含每个函数所需的头文件，并在您的应用程序中调用该函数。如有需要，辅助函数将包含在同一代码块中。

将目标 PDF 路径作为 `outputFile` 传入。多数函数会自行生成文本，不使用 `inputFile`；而读取文本、图像或字体的例外情况将在下方说明。请确保每个示例所指定的字体均已可用。

此处使用的主要 API 包括 [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/)、[ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/)、[TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/)、[HideAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/hideaction/)。

## 文本工具提示

### 为搜索到的文本添加工具提示

在所有页面中搜索生成的文本，并在匹配的矩形区域上创建 ButtonField 对象。将 AlternateName 属性设置为简短或完整的工具提示文本，并将这些字段添加到第 1 页（本示例仅创建该页）

1. 创建并保存一个包含待搜索短语的一页 PDF。
1. 重新打开 PDF，并使用 [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) 在整个文档中查找这两条短语
1. 在每个匹配项上创建一个 [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/)，将其 `AlternateName` 设置为工具提示文本，并将这些字段添加到第 1 页。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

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

### 鼠标悬停时显示隐藏文本块

搜索生成的短语，并使用其首个匹配项作为触发矩形。在第 1 页的坐标 (100, 700, 220, 740) 处添加一个隐藏的、只读的 TextBoxField，然后在按钮的 OnEnter 和 OnExit 事件上附加 HideAction 对象，以显示和隐藏该字段。

1. 创建并保存一个包含触发短语的单页 PDF。
1. 重新打开 PDF，使用 [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) 搜索该短语，并将首次匹配项作为触发矩形。
1. 在第一页添加一个隐藏的只读 [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/)，并在匹配项上放置一个 [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/)。
1. 将 [HideAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/hideaction/) 对象附加到按钮的 `OnEnter` 事件和 `OnExit` 事件，以显示和隐藏文本框。
1. 将该 PDF 保存至 `outputFile`，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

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

- [文本操作](/pdf/zh/cpp/working-with-text/)
- [在 C++ 中向 PDF 添加文本](/pdf/zh/cpp/add-text-to-pdf-file/)
- [在 C++ 中使用 FloatingBox 进行 PDF 布局](/pdf/zh/cpp/floating-box/)
- [使用 C++ 在 PDF 中替换文本](/pdf/zh/cpp/replace-text-in-pdf/)
- [使用 C++ 旋转 PDF 文本](/pdf/zh/cpp/rotate-text-inside-pdf/)
- [使用 C++ 搜索并提取 PDF 文本](/pdf/zh/cpp/search-and-get-text-from-pdf/)
- [使用 C++ 格式化 PDF 文本](/pdf/zh/cpp/text-formatting-inside-pdf/)

有关其他类型和成员，请参阅 [Aspose.PDF C++ API 参考](https://reference.aspose.com/pdf/cpp/)。
