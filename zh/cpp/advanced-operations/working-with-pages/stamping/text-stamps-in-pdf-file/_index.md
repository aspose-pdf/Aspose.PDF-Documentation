---
title: 在 C++ 中向 PDF 添加文本水印
linktitle: 文本水印
type: docs
weight: 110
url: /zh/cpp/text-stamps-in-the-pdf-file/
description: 使用 Aspose.PDF for C++ 向 PDF 页面添加文本水印，并配置其字体、颜色、位置和旋转。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中定位、旋转和设置 PDF 文本水印的样式
Abstract: 了解如何使用 Aspose.PDF for C++ 向 PDF 页面添加 TextStamp。在保存之前配置水印的字体、颜色、位置、背景模式和旋转。
---

使用 Aspose.PDF for C++ 向 PDF 页面添加文本水印，并配置其字体、颜色、位置和旋转。

## 添加带样式的文本水印

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 创建一个包含 Sample Stamp 的 [TextStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/textstamp/)。
1. 设置背景模式、位置和 90 度旋转。
1. 使用 [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/) 选择 Arial 并配置水印文本状态。
1. 在第 1 页调用 [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rotation.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <Aspose.PDF.Cpp/TextStamp.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTextStamp(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto textStamp = MakeObject<TextStamp>(u"Sample Stamp");
    textStamp->set_Background(true);
    textStamp->set_XIndent(100);
    textStamp->set_YIndent(100);
    textStamp->set_Rotate(Rotation::on90);
    textStamp->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
    textStamp->get_TextState()->set_FontSize(14.0f);
    textStamp->get_TextState()->set_FontStyle(FontStyles::Bold | FontStyles::Italic);
    textStamp->get_TextState()->set_ForegroundColor(Color::get_DarkGreen());
    document->get_Pages()->idx_get(1)->AddStamp(textStamp);
    document->Save(outputFile);
}
```
