---
title: 在 C++ 中检查 PDF 页面属性
linktitle: 获取和设置页面属性
type: docs
weight: 70
url: /zh/cpp/get-and-set-page-properties/
description: 在使用 Aspose.PDF for C++ 时，检查页数、页面框、旋转角度和颜色类型，并在保存之前计算生成文档的页数。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中读取 PDF 页面框、旋转、计数和颜色
Abstract: 了解如何使用 Aspose.PDF for C++ 检查页面框、旋转、页数和颜色类型。示例还会在保存之前计算生成文档的页数。
---

在使用 Aspose.PDF for C++ 时，检查页数、页面框、旋转和颜色类型，并在保存之前计算生成文档的页数。

## 检查页面框和旋转

该示例使用 C++17 结构化绑定。有关页面属性的更改，请参阅本节中的页面大小、裁剪和旋转指南。

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 选择第一个 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)。
1. 读取 ArtBox、BleedBox、CropBox、MediaBox、TrimBox 和 Rect。
1. 打印每个 [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) 的尺寸和坐标。
1. 打印页号和旋转。

```cpp
#include <iostream>
#include <utility>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageProperties(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    const std::pair<const char*, SharedPtr<Rectangle>> boxes[] = {
        {"ArtBox", page->get_ArtBox()},
        {"BleedBox", page->get_BleedBox()},
        {"CropBox", page->get_CropBox()},
        {"MediaBox", page->get_MediaBox()},
        {"TrimBox", page->get_TrimBox()},
        {"Rect", page->get_Rect()},
    };
    for (const auto& [name, box] : boxes) {
        std::cout << name << " : Height=" << box->get_Height()
        << ",Width=" << box->get_Width()
        << ",LLX=" << box->get_LLX() << ",LLY=" << box->get_LLY()
        << ",URX=" << box->get_URX() << ",URY=" << box->get_URY() << std::endl;
    }
    std::cout << "Page Number : " << page->get_Number() << std::endl;
    std::cout << "Rotate : " << static_cast<int>(page->get_Rotate()) << std::endl;
}
```

## 读取页数

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 从 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) 读取计数。
1. 打印页数。

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageCount(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);

    std::cout << "Page Count: " << document->get_Pages()->get_Count() << std::endl;
}
```

## 在保存之前计算页数

这将在内存中创建文档，无需输入 PDF，也不需要保存输出文件。

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并添加页面。
1. 添加 300 个 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) 段落。
1. 调用 [ProcessParagraphs()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/processparagraphs/) 来布局生成的内容。
1. 读取并打印 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) 计数。

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void GetPageCountWithoutSaving()
{
    auto document = MakeObject<Document>();

    auto page = document->get_Pages()->Add();
    for (int i = 0; i < 300; i++) {
        page->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Pages count test"));
    }
    document->ProcessParagraphs();
    std::cout << "Number of pages in document = " << document->get_Pages()->get_Count() << std::endl;
}
```

## 检查页面颜色类型

1. 将输入的 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 遍历每个 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)。
1. 读取 ColorType 并将其与 [ColorType](https://reference.aspose.com/pdf/cpp/aspose.pdf/colortype/) 枚举进行比较。
1. 打印每页的分类。

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/ColorType.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageColorType(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int pageNumber = 1; pageNumber <= document->get_Pages()->get_Count(); ++pageNumber) {
        auto colorType = document->get_Pages()->idx_get(pageNumber)->get_ColorType();
        const char* description = "undefined";
        switch (colorType) {
            case ColorType::BlackAndWhite: description = "Black and white"; break;
            case ColorType::Grayscale: description = "Gray Scale"; break;
            case ColorType::Rgb: description = "RGB"; break;
            case ColorType::Undefined: break;
        }
        std::cout << "Page # " << pageNumber << " is " << description << "." << std::endl;
    }
}
```
