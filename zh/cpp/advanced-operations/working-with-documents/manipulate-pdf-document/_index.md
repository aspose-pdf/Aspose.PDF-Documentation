---
title: "在 C++ 中操作 PDF 文档"
linktitle: "操作 PDF 文档"
type: docs
weight: 30
url: /zh/cpp/manipulate-pdf-document/
description: "验证 PDF/A 文档，创建并格式化目录，添加过期提醒，并将 PDF 与 Aspose.PDF for C++ 扁平化。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "验证 PDF/A，构建目录，并在 C++ 中扁平化 PDF 文档"
Abstract: "学习如何验证 PDF/A 文档，并使用 Aspose.PDF for C++ 创建或格式化目录。其他示例包括添加过期日期提醒，并扁平化 PDF 内容。"
---

验证 PDF/A 文档，创建并格式化目录，添加过期提醒，并将 PDF 与 Aspose.PDF for C++ 扁平化。

## 验证 PDF/A-1a

输出路径是验证报告，而不是转换后的 PDF。验证不会转换文档。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 使用报告输出路径和 PdfFormat::PDF_A_1A 调用 [Validate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/validate/)。
1. 使用布尔结果打印验证状态。

```cpp
#include <system/string.h>
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>

using namespace System;
using namespace Aspose::Pdf;

void ValidatePdfaStandardA1a(String inputFile, String outputFile) {
    auto document = System::MakeObject<Document>(inputFile);
    if (document->Validate(outputFile, PdfFormat::PDF_A_1A)) {
        Console::WriteLine(u"Document is valid according to PDF/A-1a standard.");
    }
    else {
        Console::WriteLine(u"Document is not valid according to PDF/A-1a standard.");
    }
}
```

## 验证 PDF/A-1b

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 使用报告输出路径和 PdfFormat::PDF_A_1B 调用 [Validate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/validate/)。
1. 使用布尔结果打印验证状态。

```cpp
#include <system/string.h>
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>

using namespace System;
using namespace Aspose::Pdf;

void ValidatePdfaStandardA1b(String inputFile, String outputFile) {
    auto document = System::MakeObject<Document>(inputFile);
    if (document->Validate(outputFile, PdfFormat::PDF_A_1B)) {
        Console::WriteLine(u"Document is valid according to PDF/A-1b standard.");
    }
    else {
        Console::WriteLine(u"Document is not valid according to PDF/A-1b standard.");
    }
}
```

## 添加目录

示例使用了两个默认标题，而不是从输入中检测标题 PDF。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 在位置 1 插入新页面。
1. 创建 [TocInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/tocinfo/) 并使用 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) 设置其标题。
1. 为最多两个原始页面创建 [Heading](https://reference.aspose.com/pdf/cpp/aspose.pdf/heading/) 条目。
1. 设置每个目标页面和顶部坐标，并将每个条目添加到目录页。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <system/string.h>
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Generator/TocInfo.h>
#include <Aspose.PDF.Cpp/Generator/Heading.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;


void AddTableOfContents(String inputFile, String outputFile) {
    auto document = MakeObject<Document>(inputFile);
    auto tocPage = document->get_Pages()->Insert(1);
    auto tocInfo = MakeObject<TocInfo>();
    auto title = MakeObject<TextFragment>(u"Table Of Contents");
    title->get_TextState()->set_FontSize(20);
    title->get_TextState()->set_FontStyle(FontStyles::Bold);
    tocInfo->set_Title(title);
    tocPage->set_TocInfo(tocInfo);

    const int length = 2;
    String titles[length] = { u"First page", u"Second page" };
    for (int index = 0; index < length && index + 2 <= document->get_Pages()->get_Count(); index++)
    {
        auto heading = MakeObject<Heading>(1);
        auto segment = MakeObject<TextSegment>(titles[index]);
        heading->set_TocPage(tocPage);
        heading->get_Segments()->Add(segment);
        auto destinationPage = document->get_Pages()->idx_get(index + 2);
        heading->set_DestinationPage(destinationPage);
        heading->set_Top(destinationPage->get_Rect()->get_Height());
        tocPage->get_Paragraphs()->Add(heading);
    }
    document->Save(outputFile);
}
```

## 目录各级格式表

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 插入目录页并分配 [TocInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/tocinfo/)。
1. 配置四层格式，包括边距、引导线和文本样式。
1. 插入包含 [Heading](https://reference.aspose.com/pdf/cpp/aspose.pdf/heading/) 对象的正文页，用于第 1 至第 4 级。
1. 启用自动序列号并包含在目录中。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <system/console.h>
#include <system/string.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Heading.h>
#include <Aspose.PDF.Cpp/Generator/LevelFormat.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/TocInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TabStop.h>
#include <Aspose.PDF.Cpp/Text/TabStops.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void SetTocLevels(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto tocPage = document->get_Pages()->Add();
    auto tocInfo = MakeObject<TocInfo>();
    tocInfo->set_LineDash(TabLeaderType::Solid);
    auto title = MakeObject<TextFragment>(u"Table Of Contents");
    title->get_TextState()->set_FontSize(30);
    tocInfo->set_Title(title);
    tocPage->set_TocInfo(tocInfo);

    tocInfo->set_FormatArrayLength(4);
    tocInfo->get_FormatArray()[0]->get_Margin()->set_Left(0);
    tocInfo->get_FormatArray()[0]->get_Margin()->set_Right(30);
    tocInfo->get_FormatArray()[0]->set_LineDash(TabLeaderType::Dot);
    tocInfo->get_FormatArray()[0]->get_TextState()->set_FontStyle(FontStyles::Bold | FontStyles::Italic);
    tocInfo->get_FormatArray()[1]->get_Margin()->set_Left(10);
    tocInfo->get_FormatArray()[1]->get_Margin()->set_Right(30);
    tocInfo->get_FormatArray()[1]->set_LineDash(TabLeaderType::None);
    tocInfo->get_FormatArray()[1]->get_TextState()->set_FontSize(10);
    tocInfo->get_FormatArray()[2]->get_Margin()->set_Left(20);
    tocInfo->get_FormatArray()[2]->get_Margin()->set_Right(30);
    tocInfo->get_FormatArray()[2]->get_TextState()->set_FontStyle(FontStyles::Bold);
    tocInfo->get_FormatArray()[3]->set_LineDash(TabLeaderType::Solid);
    tocInfo->get_FormatArray()[3]->get_Margin()->set_Left(30);
    tocInfo->get_FormatArray()[3]->get_Margin()->set_Right(30);
    tocInfo->get_FormatArray()[3]->get_TextState()->set_FontStyle(FontStyles::Bold);

    auto page = document->get_Pages()->Add();
    for (int level = 1; level < 5; level++) {
        auto heading = MakeObject<Heading>(level);
        heading->set_IsAutoSequence(true);
        heading->set_TocPage(tocPage);
        heading->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
        heading->get_Segments()->Add(MakeObject<TextSegment>(String::Format(u"Sample Heading {0}", level)));
        heading->set_IsInList(true);
        page->get_Paragraphs()->Add(heading);
    }

    document->Save(outputFile);
}
```

## 在目录中隐藏页码

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 插入目录页并配置 [TocInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/tocinfo/)。
1. 将 IsShowPageNumbers 设置为 false。
1. 配置各级标题格式，并将示例 [Heading](https://reference.aspose.com/pdf/cpp/aspose.pdf/heading/) 添加到新内容页面。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <system/console.h>
#include <system/string.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Heading.h>
#include <Aspose.PDF.Cpp/Generator/LevelFormat.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/TocInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void HidePageNumbersInToc(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto tocPage = document->get_Pages()->Add();
    auto tocInfo = MakeObject<TocInfo>();
    auto title = MakeObject<TextFragment>(u"Table Of Contents");
    title->get_TextState()->set_FontSize(20);
    title->get_TextState()->set_FontStyle(FontStyles::Bold);
    tocInfo->set_Title(title);
    tocInfo->set_IsShowPageNumbers(false);
    tocPage->set_TocInfo(tocInfo);

    tocInfo->set_FormatArrayLength(4);
    tocInfo->get_FormatArray()[0]->get_Margin()->set_Right(0);
    tocInfo->get_FormatArray()[0]->get_TextState()->set_FontStyle(FontStyles::Bold | FontStyles::Italic);
    tocInfo->get_FormatArray()[1]->get_Margin()->set_Left(30);
    tocInfo->get_FormatArray()[1]->get_TextState()->set_Underline(true);
    tocInfo->get_FormatArray()[1]->get_TextState()->set_FontSize(10);
    tocInfo->get_FormatArray()[2]->get_TextState()->set_FontStyle(FontStyles::Bold);
    tocInfo->get_FormatArray()[3]->get_TextState()->set_FontStyle(FontStyles::Bold);

    auto page = document->get_Pages()->Add();
    auto heading = MakeObject<Heading>(1);
    heading->set_TocPage(tocPage);

    heading->set_IsAutoSequence(true);
    heading->set_IsInList(true);
    heading->get_Segments()->Add(MakeObject<TextSegment>(u"this is heading of level 1"));
    page->get_Paragraphs()->Add(heading);

    document->Save(outputFile);
}
```

## 为目录页的页码添加前缀

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 在位置 1 插入一个目录页，并分配 [TocInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/tocinfo/)。
1. 将 PageNumbersPrefix 设置为 P。
1. 为所有剩余页面创建 [Heading](https://reference.aspose.com/pdf/cpp/aspose.pdf/heading/) 条目并分配其目标。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <system/console.h>
#include <system/string.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Heading.h>
#include <Aspose.PDF.Cpp/Generator/LevelFormat.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/TocInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CustomizePageNumbersInToc(String inputFile, String outputFile) {
    auto document = MakeObject<Document>(inputFile);
    auto tocPage = document->get_Pages()->Insert(1);
    auto tocInfo = MakeObject<TocInfo>();
    auto title = MakeObject<TextFragment>(u"Table Of Contents");
    title->get_TextState()->set_FontSize(20);
    title->get_TextState()->set_FontStyle(FontStyles::Bold);
    tocInfo->set_Title(title);
    tocInfo->set_PageNumbersPrefix(u"P");
    tocPage->set_TocInfo(tocInfo);

    for (int index = 2; index <= document->get_Pages()->get_Count(); index++) {
        auto page = document->get_Pages()->idx_get(index);
        auto heading = MakeObject<Heading>(1);
        heading->set_TocPage(tocPage);
        heading->set_DestinationPage(page);
        heading->set_Top(page->get_Rect()->get_Height());
        heading->get_Segments()->Add(MakeObject<TextSegment>(String::Format(u"Page {0}", index - 1)));
        tocPage->get_Paragraphs()->Add(heading);
    }

    document->Save(outputFile);
}
```

## 添加过期日期提醒

在支持并启用 PDF JavaScript 的查看器中显示提醒。它不会阻止访问文件，而是替换任何现有的打开操作。

1. 验证提供的日历日期。
1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 使用过期日期（月份为零基）构建 JavaScript。
1. 为 OpenAction 分配 [JavascriptAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/javascriptaction/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <system/date_time.h>
#include <system/string.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/JavascriptAction.h>

using namespace System;
using namespace Aspose::Pdf;

void SetPdfExpiryDate(String inputFile, String outputFile, int year, int month, int day)
{
    // DateTime validates the calendar date; JavaScript months are zero-based.
    const DateTime expiry(year, month, day);
    auto document = MakeObject<Document>(inputFile);
    auto code = String::Format(
        u"var expiry = new Date({0}, {1}, {2});\n"
        u"if (new Date().getTime() >= expiry.getTime())\n"
        u"    app.alert('The file is expired. You need a new one.');",
        expiry.get_Year(), expiry.get_Month() - 1, expiry.get_Day());
    // This is a viewer alert, not access control or encryption.
    document->set_OpenAction(MakeObject<Annotations::JavascriptAction>(code));
    document->Save(outputFile);
}
```

## 扁平化 PDF

平展将交互式内容转换为页面内容。如果您需要保留可编辑字段或注释，请保留原始 PDF。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 在文档上调用 [Flatten()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/flatten/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <system/console.h>
#include <system/string.h>

#include <Aspose.PDF.Cpp/Document.h>

using namespace System;
using namespace Aspose::Pdf;

void FlattenFillablePdf(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->Flatten();
    document->Save(outputFile);
}
```
