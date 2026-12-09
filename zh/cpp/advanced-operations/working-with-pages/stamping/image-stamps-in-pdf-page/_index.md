---
title: "在 C++ 中为 PDF 添加图像印章"
linktitle: "图像盖章"
type: docs
weight: 100
url: /zh/cpp/image-stamps-in-pdf-page/
description: "使用 Aspose.PDF for C++ 添加带有位置、尺寸、旋转、不透明度或质量设置的图像印章，并通过浮动框添加背景图像。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中设置 PDF 图像印章的位置与样式"
Abstract: "了解如何通过 Aspose.PDF for C++ 配置图像印章的位置、尺寸、旋转、不透明度和质量。示例中还通过浮动框添加了背景图像。"
---

使用 Aspose.PDF for C++ 添加带有位置、尺寸、旋转、不透明度或质量设置的图像印章，并通过浮动框添加背景图像。

## 添加定位图像印章

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 从 imageFile 创建 [ImageStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/imagestamp/)。
1. 设置背景模式、位置、尺寸、旋转角度和不透明度。
1. 在第 1 页调用 [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImageStamp.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rotation.h>

using namespace System;
using namespace Aspose::Pdf;

void AddImageStamp(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto imageStamp = MakeObject<ImageStamp>(imageFile);
    imageStamp->set_Background(true);
    imageStamp->set_XIndent(100);
    imageStamp->set_YIndent(100);
    imageStamp->set_Height(300);
    imageStamp->set_Width(300);
    imageStamp->set_Rotate(Rotation::on270);
    imageStamp->set_Opacity(0.5);

    document->get_Pages()->idx_get(1)->AddStamp(imageStamp);
    document->Save(outputFile);
}
```

## 设置图像图章质量

低质量设置可能影响图像外观。请检查保存后的输出效果。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 从 imageFile 创建 [ImageStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/imagestamp/)。
1. 将质量设置为 10。
1. 在第 1 页调用 [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImageStamp.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddImageStampWithQualityControl(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto imageStamp = MakeObject<ImageStamp>(imageFile);
    imageStamp->set_Quality(10);
    document->get_Pages()->idx_get(1)->AddStamp(imageStamp);
    document->Save(outputFile);
}
```

## 添加浮动框背景图像

此操作添加一个基于段落的浮动框，而非调用 AddStamp()。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 选择第 1 页，并创建一个 [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/)，尺寸为 200×100。
1. 配置位置、对齐方式、文本及边框。
1. 创建一个 [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/)，并将其设为 BackgroundImage（背景图像）。
1. 设置背景色，并将该框添加至页面段落中。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddImageAsBackgroundInFloatingBox(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto page = document->get_Pages()->idx_get(1);
    auto box = MakeObject<FloatingBox>(200.0f, 100.0f);
    box->set_Left(40);
    box->set_Top(80);
    box->set_HorizontalAlignment(HorizontalAlignment::Center);
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Text in Floating Box"));
    box->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Red()));

    auto image = MakeObject<Image>();
    image->set_File(imageFile);
    box->set_BackgroundImage(image);
    box->set_BackgroundColor(Color::get_Yellow());
    page->get_Paragraphs()->Add(box);

    document->Save(outputFile);
}
```
