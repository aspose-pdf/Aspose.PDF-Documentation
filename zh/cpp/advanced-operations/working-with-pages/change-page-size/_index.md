---
title: "在 C++ 中读取并修改 PDF 的页面尺寸"
linktitle: "更改页面大小"
type: docs
weight: 30
url: /zh/cpp/change-page-size/
description: "读取 PDF 页面尺寸，比较旋转前后矩形，并使用 Aspose.PDF for C++ 设置页面尺寸。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中检查 PDF 尺寸并设置页面大小"
Abstract: "学习如何读取 PDF 页面尺寸，并使用 Aspose.PDF for C++ 比较旋转前后页面矩形。调整大小示例设置了第一页的尺寸。"
---

读取 PDF 页面尺寸，比较旋转前后矩形，并使用 Aspose.PDF for C++ 设置页面尺寸。

## 读取第一页尺寸

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 选择第 1 页，并以 true 为参数调用 [GetPageRect()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/getpagerect/)。
1. 打印 [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) 的宽度和高度。

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageSize(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto rectangle = document->get_Pages()->idx_get(1)->GetPageRect(true);
    std::cout << rectangle->get_Width() << " : " << rectangle->get_Height() << std::endl;
}
```

## 比较页面尺寸与旋转

旋转更改仅在内存中进行；此函数不会保存 PDF。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 使用 [Rotation](https://reference.aspose.com/pdf/cpp/aspose.pdf/rotation/) 将第 1 页的旋转设为 on90。
1. 使用 false 调用 [GetPageRect()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/getpagerect/) 并打印尺寸。
1. 使用 true 调用 [GetPageRect()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/getpagerect/) 并打印尺寸。

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rotation.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageSizeRotation(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto page = document->get_Pages()->idx_get(1);
    page->set_Rotate(Rotation::on90);
    auto rectangle = page->GetPageRect(false);
    std::cout << rectangle->get_Width() << " : " << rectangle->get_Height() << std::endl;
    rectangle = page->GetPageRect(true);
    std::cout << rectangle->get_Width() << " : " << rectangle->get_Height() << std::endl;
}
```

## 设置第一页的尺寸

尺寸单位为 PDF 磅。这会更改页面的几何尺寸，但不会显式缩放现有页面内容。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 选择第一个 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)，并打印其页面框尺寸。
1. 调用 [SetPageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/setpagesize/)，设置宽度为 597.6，高度为 842.4。
1. 打印所得页面框的尺寸。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SetPageSize(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto page = document->get_Pages()->idx_get(1);
    std::cout << "Before set" << std::endl;
    std::cout << "CropBox: " << page->get_CropBox()->get_Width() << " x " << page->get_CropBox()->get_Height() << std::endl;
    std::cout << "TrimBox: " << page->get_TrimBox()->get_Width() << " x " << page->get_TrimBox()->get_Height() << std::endl;
    std::cout << "ArtBox: " << page->get_ArtBox()->get_Width() << " x " << page->get_ArtBox()->get_Height() << std::endl;
    std::cout << "BleedBox: " << page->get_BleedBox()->get_Width() << " x " << page->get_BleedBox()->get_Height() << std::endl;
    std::cout << "MediaBox: " << page->get_MediaBox()->get_Width() << " x " << page->get_MediaBox()->get_Height() << std::endl;
    page->SetPageSize(597.6, 842.4);
    std::cout << "After set" << std::endl;
    std::cout << "CropBox: " << page->get_CropBox()->get_Width() << " x " << page->get_CropBox()->get_Height() << std::endl;
    std::cout << "TrimBox: " << page->get_TrimBox()->get_Width() << " x " << page->get_TrimBox()->get_Height() << std::endl;
    std::cout << "ArtBox: " << page->get_ArtBox()->get_Width() << " x " << page->get_ArtBox()->get_Height() << std::endl;
    std::cout << "BleedBox: " << page->get_BleedBox()->get_Width() << " x " << page->get_BleedBox()->get_Height() << std::endl;
    std::cout << "MediaBox: " << page->get_MediaBox()->get_Width() << " x " << page->get_MediaBox()->get_Height() << std::endl;
    document->Save(outputFile);
}
```
