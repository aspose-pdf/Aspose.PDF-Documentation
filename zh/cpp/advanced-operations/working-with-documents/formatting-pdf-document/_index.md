---
title: "用 C++ 格式化 PDF 文档"
linktitle: "格式化 PDF 文档"
type: docs
weight: 20
url: /zh/cpp/formatting-pdf-document/
description: "检查并配置 PDF 查看器偏好、字体嵌入、字体子集和使用 Aspose.PDF for C++ 打开的缩放级别。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "配置 PDF 查看器首选项、字体和打开时的缩放比例（C++）"
Abstract: "学习如何阅读和配置 PDF 查看器首选项，以及 Aspose.PDF for C++。示例还涵盖字体嵌入、字体子集、默认字体和文档打开时的缩放比例。"
---

检查并配置 PDF 查看器偏好、字体嵌入、字体子集和使用 Aspose.PDF for C++ 打开的缩放级别。

## 阅读查看器首选项

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 从 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 读取窗口、方向、页面布局和页面模式属性。
1. 打印属性值。

```cpp
#include <system/string.h>
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DOM/PageMode.h>
#include <Aspose.PDF.Cpp/PageLayout.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace System::Diagnostics;

void GetDocumentWindow(String inputFile) {
    auto document = MakeObject<Document>(inputFile);
    System::Console::WriteLine(u"CenterWindow: {0}", document->get_CenterWindow());
    System::Console::WriteLine(u"Direction: {0}", document->get_Direction());
    System::Console::WriteLine(u"DisplayDocTitle: {0}", document->get_DisplayDocTitle());
    System::Console::WriteLine(u"FitWindow: {0}", document->get_FitWindow());
    System::Console::WriteLine(u"HideMenuBar: {0}", document->get_HideMenubar());
    System::Console::WriteLine(u"HideToolBar: {0}", document->get_HideToolBar());
    System::Console::WriteLine(u"HideWindowUI: {0}", document->get_HideWindowUI());
    System::Console::WriteLine(u"NonFullScreenPageMode: {0}", document->get_NonFullScreenPageMode());
    System::Console::WriteLine(u"PageLayout: {0}", document->get_PageLayout());
    System::Console::WriteLine(u"PageMode: {0}", document->get_PageMode());
}
```

## 设置查看器首选项

PDF 查看器决定如何应用这些显示首选项。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 在 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 上设置窗口和界面首选项。
1. 选择从右到左方向、两栏左布局和使用缩略图页面模式。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <system/string.h>
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DOM/PageMode.h>
#include <Aspose.PDF.Cpp/PageLayout.h>
#include <Aspose.PDF.Cpp/Direction.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace System::Diagnostics;

void SetDocumentWindow(String inputFile, String outputFile) {
    auto document = MakeObject<Document>(inputFile);
    document->set_CenterWindow(true);
    document->set_Direction(Direction::R2L);
    document->set_DisplayDocTitle(true);
    document->set_FitWindow(true);
    document->set_HideMenubar(true);
    document->set_HideToolBar(true);
    document->set_HideWindowUI(true);
    document->set_NonFullScreenPageMode(PageMode::UseOC);
    document->set_PageLayout(PageLayout::TwoColumnLeft);
    document->set_PageMode(PageMode::UseThumbs);
    document->Save(outputFile);
}
```

## 在现有 PDF 中嵌入字体

在执行环境中提供必要的字体。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 在 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 上启用 EmbedStandardFonts。
1. 遍历页面字体资源，并将 IsEmbedded 设置为 true，适用于每个未嵌入的 [Font](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/font/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <system/string.h>
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace System::Diagnostics;

void EmbeddedFonts(String inputFile, String outputFile) {
    auto document = MakeObject<Document>(inputFile);
    document->set_EmbedStandardFonts(true);
    for (auto& page : document->get_Pages()) {
        for (auto& pageFont : page->get_Resources()->get_Fonts()) {
            if (!pageFont->get_IsEmbedded()) {
                pageFont->set_IsEmbedded(true);
            }
        }
    }
    document->Save(outputFile);
}
```

## 将字体嵌入到一个新的 PDF 中

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并添加一个页面。
1. 查找 Arial 字体并使用 [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/)，并将 IsEmbedded 设置为 true 于 [Font](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/font/)。
1. 将字体分配给文本状态并将其应用于文本段落。
1. 将段落添加到 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)，并将片段添加到页面。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <system/string.h>
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace System::Diagnostics;

void EmbeddedFontsInNewDocument(String outputFile) {
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto fragment = MakeObject<TextFragment>(u"");
    auto segment = MakeObject<TextSegment>(u" This is a sample text using Custom font.");
    auto textState = MakeObject<TextState>();
    auto font = FontRepository::FindFont(u"Arial");
    font->set_IsEmbedded(true);
    textState->set_Font(font);
    segment->set_TextState(textState);
    fragment->get_Segments()->Add(segment);
    page->get_Paragraphs()->Add(fragment);
    document->Save(outputFile);
}
```

## 设置保存时的默认字体

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 创建 [PdfSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfsaveoptions/) 并将 DefaultFontName 设置为 Arial。
1. 使用输出路径和保存选项调用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <system/string.h>
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PdfSaveOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace System::Diagnostics;

void SetDefaultFont(String inputFile, String outputFile) {
    auto document = MakeObject<Document>(inputFile);
    auto saveOptions = MakeObject<PdfSaveOptions>();
    saveOptions->set_DefaultFontName(u"Arial");
    document->Save(outputFile, saveOptions);
}
```

## 列出文档字体

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 通过文档字体工具检索所有字体。
1. 从每个 [Font](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/font/) 读取 FontName 并打印。

```cpp
#include <system/string.h>
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace System::Diagnostics;

void GetAllFonts(String inputFile) {
    auto document = MakeObject<Document>(inputFile);
    for (auto& font : document->get_FontUtilities()->GetAllFonts()) {
        System::Console::WriteLine(font->get_FontName());
    }
}
```

## 内嵌字体的子集

该替代的 SubsetAllFonts 调用在源代码中仍被注释掉。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 通过文档字体工具调用 SubsetFonts()，仅对内嵌字体进行子集化。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <system/string.h>
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontCollection.h>
#include <Aspose.PDF.Cpp/CommonData/Text/Fonts/Utilities/FontSubsetStrategy.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace System::Diagnostics;

void ImproveFontsEmbedding(String inputFile, String outputFile) {
    auto document = MakeObject<Document>(inputFile);
    //document->get_FontUtilities()->SubsetFonts(FontSubsetStrategy::SubsetAllFonts);
    document->get_FontUtilities()->SubsetFonts(FontSubsetStrategy::SubsetEmbeddedFontsOnly);
    document->Save(outputFile);

}
```

## 设置打开时的缩放比例

示例设置 50% 的打开缩放比例，并替换现有的打开操作。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 检查文档至少包含一页。
1. 为第 1 页创建一个 [XYZExplicitDestination](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/xyzexplicitdestination/)，缩放比例为 0.5。
1. 将目标包裹在一个 [GoToAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotoaction/) 中，并将其设置为文档的 OpenAction。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <system/string.h>
#include <system/exceptions.h>
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontCollection.h>
#include <Aspose.PDF.Cpp/CommonData/Text/Fonts/Utilities/FontSubsetStrategy.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToAction.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/XYZExplicitDestination.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Annotations;

void SetZoomFactor(String inputFile, String outputFile) {
    auto document = MakeObject<Document>(inputFile);
    if (document->get_Pages()->get_Count() == 0) {
        throw System::InvalidOperationException(u"Cannot set an opening page on an empty document.");
    }
    auto action = MakeObject<GoToAction>(MakeObject<XYZExplicitDestination>(1, 0.0, 0.0, 0.5));
    document->set_OpenAction(action);
    document->Save(outputFile);
}
```

## 读取打开时的缩放比例

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 将 OpenAction 转换为 [GoToAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotoaction/)。
1. 将其目标转换为 [XYZExplicitDestination](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/xyzexplicitdestination/)。
1. 如果有缩放比例则打印 Zoom，否则打印缩放比例未设置。

```cpp
#include <system/string.h>
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontCollection.h>
#include <Aspose.PDF.Cpp/CommonData/Text/Fonts/Utilities/FontSubsetStrategy.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToAction.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/XYZExplicitDestination.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Annotations;

void GetZoomFactor(String inputFile) {
    auto document = MakeObject<Document>(inputFile);
    auto action = System::ExplicitCast<GoToAction>(document->get_OpenAction());
    if (action == nullptr) {
        System::Console::WriteLine(u"Zoom: not set");
        return;
    }
    if (action != nullptr) {
        auto destination = System::ExplicitCast<XYZExplicitDestination>(action->get_Destination());
        if (destination != nullptr) {
            System::Console::WriteLine(u"Zoom: {0}", destination->get_Zoom());
        }
        else {
            System::Console::WriteLine(u"Zoom: not set");
        }
    }
}
```
