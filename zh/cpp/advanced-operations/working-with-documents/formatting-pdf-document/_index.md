---
title: 在 C++ 中格式化 PDF 文档
linktitle: 格式化 PDF 文档
type: docs
weight: 20
url: /zh/cpp/formatting-pdf-document/
description: 使用 Aspose.PDF for C++ 检查并配置 PDF 查看器首选项、字体嵌入、字体子集及打开缩放设置。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中配置 PDF 查看器首选项、字体和打开缩放
Abstract: 了解如何使用 Aspose.PDF for C++ 读取和配置 PDF 查看器首选项。 示例还包括字体嵌入、字体子集、默认字体以及文档打开时的缩放。
---

检查并配置 PDF 查看器首选项、字体嵌入、字体子集以及使用 Aspose.PDF for C++ 打开的缩放比例（适用于 C++）。

## 读取查看器首选项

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

1. 将输入的 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 在 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 上设置窗口和界面首选项。
1. 选择从右到左方向、TwoColumnLeft 布局和 UseThumbs 页面模式。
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

1. 打开输入的 PDF 作为一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 在 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 上启用 EmbedStandardFonts。
1. 遍历页面字体资源，并在每个未嵌入的字体上设置 IsEmbedded [Font](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/font/)。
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

## 在新的 PDF 中嵌入字体

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并添加一个页面。
1. 在 [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/) 中查找 Arial 并在 [Font](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/font/) 上设置 IsEmbedded。
1. 将字体分配给文本状态并将其应用于文本段。
1. 将该段添加到 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)，并将该片段添加到页面。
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

## 设置保存的默认字体

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 创建 [PdfSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfsaveoptions/) 并将 DefaultFontName 设置为 Arial。
1. 调用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 并传入输出路径和保存选项。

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

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 通过文档字体工具检索所有字体。
1. 读取每个 [Font](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/font/) 中的 FontName 并打印它。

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

## 子集嵌入字体

在源代码中，备选的 SubsetAllFonts 调用仍然被注释掉。

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用 SubsetEmbeddedFontsOnly 通过文档字体实用程序调用 SubsetFonts()。
1. 保存结果使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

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

## 设置打开时的缩放

示例将打开时的缩放比例设置为 50%，并替换现有的打开操作。

1. 打开输入 PDF 作为一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 检查文档至少有一页。
1. 为第 1 页创建一个 [XYZExplicitDestination](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/xyzexplicitdestination/)，缩放比例为 0.5。
1. 将目标包装在 [GoToAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotoaction/) 中，并将其指定为文档的 OpenAction。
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

## 读取打开时的缩放

1. 打开输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 将 OpenAction 强制转换为 [GoToAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotoaction/)。
1. 将其目标转换为 [XYZExplicitDestination](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/xyzexplicitdestination/)。
1. 如果可用则打印 Zoom，否则打印未设置。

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
