---
title: 在 C++ 中创建 Tagged PDF 文档
linktitle: 创建 Tagged PDF
type: docs
weight: 10
url: /zh/cpp/create-tagged-pdf/
description: 使用 C++ 创建 Tagged PDF，包含标题、图形、表单、目录、自动标记以及 PDF/UA 验证。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中构建 Tagged PDF 结构并验证 PDF/UA
Abstract: 了解如何使用 Aspose.PDF for C++ 创建带标记的 PDF 内容，包括标题、段落、图形、表单字段和目录。示例还演示了自动标记和 PDF/UA-1 验证。
---

使用 Aspose.PDF for C++（适用于 C++）构建 PDF 内容的逻辑结构树，设置语言和标题元数据，并将可见内容与结构元素关联。此页面涵盖标记文档的创建、文本样式、图像、表单字段、目录、自动标记和验证。

## 创建一个简单的标记 PDF

在逻辑结构树中构建一个包含标题和段落的文档。

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并使用 [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/) 获取其 [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)。
1. 使用 [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 和 [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 设置文档标题和语言。
1. 使用 [CreateHeaderElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 和 [CreateParagraphElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).创建标题和段落。
1. 设置它们的文本，并将它们附加到 [get_RootElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)，使用 [AppendChild()](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/element/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存文档。

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void CreateTaggedPdfDocumentSimple(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    auto rootElement = taggedContent->get_RootElement();

    taggedContent->SetTitle(u"Tagged Pdf Document");
    taggedContent->SetLanguage(u"en-US");

    auto mainHeader = taggedContent->CreateHeaderElement();
    mainHeader->SetText(u"Main Header");

    auto paragraphElement = taggedContent->CreateParagraphElement();
    paragraphElement->SetText(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aenean nec lectus ac sem faucibus imperdiet. Sed ut erat ac magna ullamcorper hendrerit. Cras pellentesque libero semper, gravida magna sed, luctus leo.");

    rootElement->AppendChild(mainHeader, true);
    rootElement->AppendChild(paragraphElement, true);
    document->Save(outputFile);
}
```

## 创建带有内联引号的标记 PDF

在段落中合并 span 和强调的引文。

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)，并使用 [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/) 获取其 [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)。
1. 使用 [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 和 [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 设置文档标题和语言。
1. 创建一级标题和一个段落。
1. 设置段落的字体和边距。
1. 创建内联跨度和引用，使用 [CreateSpanElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 和 [CreateQuoteElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)。
1. 通过 [StructureTextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/structuretextstate/) 为引用应用粗体和斜体格式。
1. 将内联元素追加到段落中，然后将标题和段落追加到根节点。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存文档。

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/ILSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureTextState.h>
#include <Aspose.PDF.Cpp/Tagged/PositionSettings.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;
using namespace Aspose::Pdf::Text;

void CreateTaggedPdfDocumentAdv(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    auto rootElement = taggedContent->get_RootElement();

    taggedContent->SetTitle(u"Tagged Pdf Document");
    taggedContent->SetLanguage(u"en-US");

    auto header1 = taggedContent->CreateHeaderElement(1);
    header1->SetText(u"Header Level 1");

    auto paragraphWithQuotes = taggedContent->CreateParagraphElement();
    paragraphWithQuotes->get_StructureTextState()->set_Font(FontRepository::FindFont(u"Arial"));

    auto positionSettings = MakeObject<PositionSettings>();
    positionSettings->set_Margin(MakeObject<MarginInfo>(10, 5, 10, 5));
    paragraphWithQuotes->AdjustPosition(positionSettings);

    auto spanElement1 = taggedContent->CreateSpanElement();
    spanElement1->SetText(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aenean nec lectus ac sem faucibus imperdiet. Sed ut erat ac magna ullamcorper hendrerit. ");

    auto quoteElement = taggedContent->CreateQuoteElement();
    quoteElement->SetText(u"Sed vulputate, quam sed lacinia luctus, ipsum nibh fringilla purus.");
    quoteElement->get_StructureTextState()->set_FontStyle(FontStyles::Bold | FontStyles::Italic);

    auto spanElement2 = taggedContent->CreateSpanElement();
    spanElement2->SetText(u" Sed non consectetur elit.");

    paragraphWithQuotes->AppendChild(spanElement1, true);
    paragraphWithQuotes->AppendChild(quoteElement, true);
    paragraphWithQuotes->AppendChild(spanElement2, true);

    rootElement->AppendChild(header1, true);
    rootElement->AppendChild(paragraphWithQuotes, true);
    document->Save(outputFile);
}
```

## 设置文档和元素语言

定义文档元数据并识别每个多语言段落的语言。

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)，并使用 [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/).获取其 [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)。
1. 使用 [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 和 [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 设置文档标题和语言。
1. 创建一级标题。
1. 创建包含英文、德文、法文和西班牙文的段落。
1. 在每个 [StructureElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/structureelement/) 上设置语言并将其追加到根目录。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存文档。

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void SetLanguageAndTitle(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    taggedContent->SetTitle(u"Example Tagged Document");
    taggedContent->SetLanguage(u"en-US");

    auto header = taggedContent->CreateHeaderElement(1);
    header->SetText(u"Phrase on different languages");
    taggedContent->get_RootElement()->AppendChild(header, true);

    {
        auto paragraph = taggedContent->CreateParagraphElement();
        paragraph->SetText(u"Hello, World!");
        paragraph->set_Language(u"en-US");
        taggedContent->get_RootElement()->AppendChild(paragraph, true);
    }
    {
        auto paragraph = taggedContent->CreateParagraphElement();
        paragraph->SetText(u"Hallo Welt!");
        paragraph->set_Language(u"de-DE");
        taggedContent->get_RootElement()->AppendChild(paragraph, true);
    }
    {
        auto paragraph = taggedContent->CreateParagraphElement();
        paragraph->SetText(u"Bonjour le monde!");
        paragraph->set_Language(u"fr-FR");
        taggedContent->get_RootElement()->AppendChild(paragraph, true);
    }
    {
        auto paragraph = taggedContent->CreateParagraphElement();
        paragraph->SetText(u"Hola Mundo!");
        paragraph->set_Language(u"es-ES");
        taggedContent->get_RootElement()->AppendChild(paragraph, true);
    }

    document->Save(outputFile);
}
```

## 样式标记文本

对标记的段落应用字体大小、颜色和字体样式。

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)，并使用 [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/) 获取其 [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)。
1. 使用 [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 和 [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 设置文档标题和语言。
1. 创建一个段落并将其追加到根节点。
1. 将其 [StructureTextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/structuretextstate/) 设置为 18 磅红色斜体文本。
1. 设置段落文本。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存文档。

```cpp

#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureTextState.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>

using namespace Aspose::Pdf::Text;
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void AddStyle(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();

    taggedContent->SetTitle(u"Tagged Pdf Document");
    taggedContent->SetLanguage(u"en-US");

    auto paragraphElement = taggedContent->CreateParagraphElement();
    taggedContent->get_RootElement()->AppendChild(paragraphElement, true);

    paragraphElement->get_StructureTextState()->set_FontSize(18.0f);
    paragraphElement->get_StructureTextState()->set_ForegroundColor(Color::get_Red());
    paragraphElement->get_StructureTextState()->set_FontStyle(FontStyles::Italic);
    paragraphElement->SetText(u"Red italic text.");

    document->Save(outputFile);
}
```

## 定位已标记的段落

通过 PositionSettings 调整段落边距和布局标志。

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并使用 [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/) 获取其 [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)。
1. 设置文档标题和语言为 [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 和 [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)。
1. 创建一个段落，设置其文本，并将其附加到根节点。
1. 创建 PositionSettings 并配置边距、对齐方式和分页标志。
1. 使用 AdjustPosition() 应用位置设置。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存文档。

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>
#include <Aspose.PDF.Cpp/Tagged/PositionSettings.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void AdjustPosition(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();

    taggedContent->SetTitle(u"Tagged Pdf Document");
    taggedContent->SetLanguage(u"en-US");

    auto paragraph = taggedContent->CreateParagraphElement();
    taggedContent->get_RootElement()->AppendChild(paragraph, true);
    paragraph->SetText(u"Text.");

    auto positionSettings = MakeObject<PositionSettings>();
    auto marginInfo = MakeObject<MarginInfo>();
    marginInfo->set_Left(300);
    marginInfo->set_Top(20);
    marginInfo->set_Right(0);
    marginInfo->set_Bottom(0);
    positionSettings->set_Margin(marginInfo);
    positionSettings->set_HorizontalAlignment(HorizontalAlignment::None);
    positionSettings->set_VerticalAlignment(VerticalAlignment::None);
    positionSettings->set_IsFirstParagraphInColumn(false);
    positionSettings->set_IsKeptWithNext(false);
    positionSettings->set_IsInNewPage(false);
    positionSettings->set_IsInLineParagraph(false);
    paragraph->AdjustPosition(positionSettings);

    document->Save(outputFile);
}
```

## 添加带标签的图形

插入带有替代描述、标题和自定义标签的图像。

提供现有的图像文件。示例描述是占位符；请用您图像的描述替换它们。

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并使用 [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/) 获取其 [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)。
1. 使用 [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 和 [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 设置文档标题和语言。
1. 创建一个 [FigureElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/figureelement/)，并使用 [CreateFigureElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 将其追加到根。
1. 设置替代文本、标题和自定义标签。
1. 使用 SetImage() 从 imageFile 加载图像。
1. 配置图像边距并应用 AdjustPosition()。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存文档。

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/IllustrationElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>
#include <Aspose.PDF.Cpp/Tagged/PositionSettings.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void IllustrateStructureElements(System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();

    taggedContent->SetTitle(u"Tagged Pdf Document");
    taggedContent->SetLanguage(u"en-US");

    auto figure1 = taggedContent->CreateFigureElement();
    taggedContent->get_RootElement()->AppendChild(figure1, true);
    figure1->set_AlternativeText(u"Figure One");
    figure1->set_Title(u"Image 1");
    figure1->SetTag(u"Fig1");
    figure1->SetImage(imageFile, 300);

    auto positionSettings = MakeObject<PositionSettings>();
    auto marginInfo = MakeObject<MarginInfo>();
    marginInfo->set_Left(50);
    marginInfo->set_Top(20);
    positionSettings->set_Margin(marginInfo);
    figure1->AdjustPosition(positionSettings);

    document->Save(outputFile);
}
```

## 标记签名表单字段

将签名字段与结构树中的表单元素关联。

此示例创建了一个签名字段；它并未对文档进行签名。

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并使用 [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/) 获取其 [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)。
1. 添加页面并在矩形内创建一个 [SignatureField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/)。
1. 设置其部分名称和替代名称。
1. 将字段添加到文档表单。
1. 使用 [CreateFormElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 创建一个表单结构元素并设置其替代文本。
1. 使用 Tag() 将字段关联到元素，并将该元素追加到根节点。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存文档。

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/SignatureField.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/IllustrationElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;
using namespace Aspose::Pdf::Forms;

void CreatePdfWithTaggedFormField(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto taggedContent = document->get_TaggedContent();
    auto rootElement = taggedContent->get_RootElement();

    auto signatureField = MakeObject<SignatureField>(page, MakeObject<Rectangle>(50, 50, 100, 100, true));
    signatureField->set_PartialName(u"Signature1");
    signatureField->set_AlternateName(u"signature 1");

    auto formFields = document->get_Form();
    formFields->Add(System::StaticCast<Field>(signatureField));

    auto form = taggedContent->CreateFormElement();
    form->set_AlternativeText(u"form 1");
    form->Tag(signatureField);
    rootElement->AppendChild(form, true);

    document->Save(outputFile);
}
```

## 创建一个带标签的目录

将目录条目连接到文档结构中的标题。

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并获取它的 [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 使用 [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/)。
1. 使用 [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 设置文档语言。
1. 添加目录页并分配 TocInfo。
1. 创建一个带有 [CreateTOCElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 的目录结构元素，并将其附加到根节点。
1. 添加一个内容页和一个一级标题。
1. 使用 [CreateTOCIElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/), 创建目录项，将标题条目添加到目录页，并使用 AddRef() 引用该标题。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存文档。

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/TOCInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/GroupingElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void CreatePdfWithTocPage(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto content = document->get_TaggedContent();
    auto rootElement = content->get_RootElement();
    content->SetLanguage(u"en-US");

    auto tocPage = document->get_Pages()->Add();
    tocPage->set_TocInfo(MakeObject<TocInfo>());

    auto tocElement = content->CreateTOCElement();
    rootElement->AppendChild(tocElement, true);

    document->get_Pages()->Add();

    auto header = content->CreateHeaderElement(1);
    header->SetText(u"1. Header");
    rootElement->AppendChild(header, true);

    auto toci = content->CreateTOCIElement();
    tocElement->AppendChild(toci, true);
    header->AddEntryToTocPage(tocPage, toci);
    toci->AddRef(header);

    document->Save(outputFile);
}
```

## 创建带有嵌套条目的目录

将目录标题链接到标题，并将子标题作为嵌套列表项包含。

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并使用 [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/) 获取其 [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/)。
1. 设置文档语言并创建带可见标题的目录页。
1. 创建目录元素，并使用 LinkTocPageTitleToHeaderElement() 将页面标题关联到标题。
1. 添加第一个标题及其目录项。
1. 创建一个包含 [CreateListElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) 和 [CreateListLIElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).的子标题条目列表。
1. 将每个子标题添加到目录页，并使用 AddRef() 链接其条目。
1. 将列表追加到第一个目录项，并添加第二个标题和目录项。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存文档。

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/TOCInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/GroupingElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureTextState.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;
using namespace Aspose::Pdf::Text;

void CreatePdfWithTocPageAdvanced(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto content = document->get_TaggedContent();
    auto rootElement = content->get_RootElement();
    content->SetLanguage(u"en-US");

    auto tocPage = document->get_Pages()->Add();
    tocPage->set_TocInfo(MakeObject<TocInfo>());
    tocPage->get_TocInfo()->set_Title(MakeObject<TextFragment>(u"Table of Contents"));

    auto tocElement = content->CreateTOCElement();
    auto headerForTocPageTitle = content->CreateHeaderElement(1);
    tocElement->LinkTocPageTitleToHeaderElement(tocPage, headerForTocPageTitle);

    rootElement->AppendChild(headerForTocPageTitle, true);
    rootElement->AppendChild(tocElement, true);

    document->get_Pages()->Add();

    auto header = content->CreateHeaderElement(1);
    header->SetText(u"1. Header");
    rootElement->AppendChild(header, true);

    auto toci = content->CreateTOCIElement();
    tocElement->AppendChild(toci, true);
    header->AddEntryToTocPage(tocPage, toci);
    toci->AddRef(header);

    auto listElement = content->CreateListElement();
    for (int i = 1; i < 4; i++) {
        auto li = content->CreateListLIElement();
        listElement->AppendChild(li, true);

        auto subHeader = content->CreateHeaderElement(2);
        subHeader->get_StructureTextState()->set_FontSize(14.0f);
        subHeader->set_Language(u"en-US");
        subHeader->SetText(String::Format(u"1.{0} subheader ", i));
        subHeader->AddEntryToTocPage(tocPage, li);
        li->AddRef(subHeader);

        auto p = content->CreateParagraphElement();
        p->SetText(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit.");
        p->set_Language(u"en-US");

        rootElement->AppendChild(subHeader, true);
        rootElement->AppendChild(p, true);
    }
    toci->AppendChild(listElement, true);

    auto header2 = content->CreateHeaderElement(1);
    header2->SetText(u"2. Header");
    rootElement->AppendChild(header2, true);

    auto toci2 = content->CreateTOCIElement();
    tocElement->AppendChild(toci2, true);
    header2->AddEntryToTocPage(tocPage, toci2);
    toci2->AddRef(header2);

    document->Save(outputFile);
}
```

## 使用自动标记转换为 PDF/UA

在将现有 PDF 转换为 PDF/UA-1 时启用自动标记。

示例使用 ConvertErrorAction::Delete，它可以删除无法转换的对象。请检查转换日志并验证输出；函数的完成并不意味着符合 PDF/UA 标准。

1. 将输入的 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 创建 [PdfFormatConversionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformatconversionoptions/)，使用 logFile、PDF_UA_1 和 ConvertErrorAction::Delete。
1. 创建 [AutoTaggingSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf/autotaggingsettings/), 启用自动标记，并选择自动标题识别。
1. 将标记设置分配给转换选项。
1. 调用 [Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) 并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/AutoTaggingSettings.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/PdfFormatConversionOptions.h>
#include <Aspose.PDF.Cpp/PdfToMarkdown/MarkdownOptions/HeadingRecognitionStrategy.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void ConvertToPdfUaWithAutomaticTagging(System::String inputFile, System::String outputFile, System::String logFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto options = MakeObject<PdfFormatConversionOptions>(
    logFile, PdfFormat::PDF_UA_1, ConvertErrorAction::Delete);

    auto autoTaggingSettings = MakeObject<AutoTaggingSettings>();
    autoTaggingSettings->set_EnableAutoTagging(true);
    autoTaggingSettings->set_HeadingRecognitionStrategy(HeadingRecognitionStrategy::Auto);
    options->set_AutoTaggingSettings(autoTaggingSettings);

    document->Convert(options);
    document->Save(outputFile);
}
```

## 针对 PDF/UA-1 验证已标记的 PDF

检查输入文档并将验证报告写入日志文件。

false 结果表示文档未通过验证。编写报告或完成该功能并不意味着输入符合要求。

1. 打开输入的 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 调用 [Validate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)，使用 logFile 和 PdfFormat::PDF_UA_1。
1. 打印返回的布尔结果。
1. 审阅验证报告，查找任何报告的失败。

```cpp

#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void ValidateTaggedPdf(System::String inputFile, System::String logFile)
{
    auto document = MakeObject<Document>(inputFile);
    bool isValid = document->Validate(logFile, PdfFormat::PDF_UA_1);
    std::cout << "Is Valid: " << isValid << std::endl;
}
```
