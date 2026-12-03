---
title: 在 C++ 中为 PDF 添加页码
linktitle: 页码印章
type: docs
weight: 120
url: /zh/cpp/add-page-number/
description: 使用 Aspose.PDF for C++ 为首个 PDF 页面添加页码印章，或在所有页面使用罗马数字印章。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中使用十进制或罗马数字印章为 PDF 页面编号
Abstract: 了解如何使用 Aspose.PDF for C++ 为首个 PDF 页面添加页码印章。第二个示例在所有页面上应用罗马数字印章。
---

使用 Aspose.PDF for C++ 在首个 PDF 页面添加页码印章，或在所有页面使用罗马数字印章。

## 为首页编号

仅对首页加印章。总页数会插入到格式字符串中。

1. 将输入的 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 创建一个 [PageNumberStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagenumberstamp/)，并使用 # 作为当前页占位符设置 Format。
1. 将底部边距、对齐方式和 StartingNumber 设置为 1。
1. 使用来自 [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/) 的 Arial 配置文本状态。
1. 在第 1 页调用 [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/PageNumberStamp.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddPageNumStamp(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto pageNumberStamp = MakeObject<PageNumberStamp>();
    pageNumberStamp->set_Background(false);
    pageNumberStamp->set_Format(String::Format(u"Page # of {0}", document->get_Pages()->get_Count()));
    pageNumberStamp->set_BottomMargin(10);
    pageNumberStamp->set_HorizontalAlignment(HorizontalAlignment::Center);
    pageNumberStamp->set_StartingNumber(1);
    pageNumberStamp->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
    pageNumberStamp->get_TextState()->set_FontSize(14.0f);
    pageNumberStamp->get_TextState()->set_FontStyle(FontStyles::Bold | FontStyles::Italic);
    pageNumberStamp->get_TextState()->set_ForegroundColor(Color::get_BlueViolet());

    document->get_Pages()->idx_get(1)->AddStamp(pageNumberStamp);
    document->Save(outputFile);
}
```

## 使用罗马数字为所有页面编号

1. 将输入 PDF 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 创建一个 StartingNumber 为 42 的 [PageNumberStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagenumberstamp/)。
1. 将 [NumberingStyle](https://reference.aspose.com/pdf/cpp/aspose.pdf/numberingstyle/) 设置为 NumeralsRomanUppercase。
1. 配置对齐方式、边距和文本状态。
1. 为每个 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) 调用 [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/NumberingStyle.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/PageNumberStamp.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddPageNumStampRoman(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto pageNumberStamp = MakeObject<PageNumberStamp>();
    pageNumberStamp->set_Background(false);
    pageNumberStamp->set_BottomMargin(10);
    pageNumberStamp->set_HorizontalAlignment(HorizontalAlignment::Center);
    pageNumberStamp->set_StartingNumber(42);
    pageNumberStamp->set_NumberingStyle(NumberingStyle::NumeralsRomanUppercase);
    pageNumberStamp->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
    pageNumberStamp->get_TextState()->set_FontSize(14.0f);
    pageNumberStamp->get_TextState()->set_FontStyle(FontStyles::Bold);
    pageNumberStamp->get_TextState()->set_ForegroundColor(Color::get_BlueViolet());

    for (const auto& page : document->get_Pages()) {
        page->AddStamp(pageNumberStamp);
    }
    document->Save(outputFile);
}
```
