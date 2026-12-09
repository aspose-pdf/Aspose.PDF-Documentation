---
title: "从 PDF 中使用 C++ 提取矢量图形"
linktitle: "从 PDF 提取矢量数据"
type: docs
weight: 80
url: /zh/cpp/extract-vector-data-from-pdf/
description: "检查矢量图形属性，并使用 Aspose.PDF for C++ 导出页面或元素图形为 SVG。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "检查 PDF 矢量元素，并使用 C++ 导出 SVG"
Abstract: "学习如何使用 Aspose.PDF for C++ 中的 GraphicsAbsorber 检查图形元素的边界、位置和操作符计数。示例将页面图形或选定元素导出为 SVG，并演示如何组合序列化的元素内容。"
---

检查矢量图形属性，并使用 Aspose.PDF for C++ 导出页面或元素图形为 SVG。

## 检查图形元素

为第 1 页上检测到的图形写出边界、位置和操作符计数。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 创建一个 [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) 并访问第 1 页。
1. 遍历其 [GraphicElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/) 集合。
1. 读取矩形、位置和操作符计数。
1. 将报告写入输出文件。

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>
#include <system/text/string_builder.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;
using namespace System;

void ExtractGraphicsElements(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<GraphicsAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    auto text = MakeObject<System::Text::StringBuilder>();
    int index = 1;
    for (auto& element : absorber->get_Elements()) {
        text->Append(u"Element ")->Append(index)
            ->Append(u": Rectangle = ")
            ->Append(element->get_Rectangle())
            ->Append(u", Position = ")
            ->Append(element->get_Position())
            ->Append(u", Operators = ")
            ->Append(element->get_Operators()->get_Count())
            ->Append(u"\n");
        index++;
    }
    System::IO::File::WriteAllText(outputFile, text->ToString());
}
```

## 将页面矢量图形保存为 SVG

尝试从第 1 页导出矢量图形。

示例未检查方法的返回值。在使用输出前，请检查导出是否成功。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 选择第一个 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)。
1. 使用输出路径调用 [TrySaveVectorGraphics()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void SaveVectorGraphicsToSvg(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    page->TrySaveVectorGraphics(outputFile);
}
```

## 将图形元素保存为单独的 SVG 文件

将每个吸收的图形元素导出到子路径目录中的文件。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 使用 [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) 访问第 1 页。
1. 创建子路径输出目录。
1. 遍历 [GraphicElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/) 集合。
1. 使用唯一的 subpath_N.svg 文件名调用 [SaveToSvg()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/)。

```cpp
#include <system/io/directory.h>
#include <system/io/path.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;
using namespace System;

void ExtractSubpathsToSvgs(System::String inputFile, System::String outputDir)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<GraphicsAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));
    auto subpathsDir = System::IO::Path::Combine(outputDir, u"subpaths");
    System::IO::Directory::CreateDirectory_(subpathsDir);

    int index = 1;
    for (auto& element : absorber->get_Elements()) {
        element->SaveToSvg(System::IO::Path::Combine(subpathsDir, u"subpath_" + System::ObjectExt::ToString(index) + u".svg"));
        index++;
    }
}
```

## 将图形元素合并为一个 SVG

从已吸收元素的序列化内容构建 SVG 文档。

该辅助函数检查缺失的 SVG 标签，但仅是一个基于字符串的提取辅助工具；它不会合并包装器属性，也不会解析命名空间和 ID 冲突。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 使用 [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) 访问第 1 页。
1. 在 StringBuilder 中创建一个 SVG 根元素。
1. 使用 [SaveToSvg()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/) 序列化每个 [GraphicElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/)。
1. 使用 extractSvgContent() 方法剥离其外部的 SVG 包装器。
1. 追加内部内容，关闭 SVG 根元素，并写入输出文件。

```cpp
#include <system/io/file.h>
#include <system/text/string_builder.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;
using namespace System;

String extractSvgContent(String svgData);

void ExtractListOfElementsToSingleImage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<GraphicsAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    auto svg = MakeObject<System::Text::StringBuilder>();

    svg->Append(u"<svg xmlns=\"http://www.w3.org/2000/svg\">\n");
    for (auto& element : absorber->get_Elements()) {
        auto svgData = element->SaveToSvg();
        auto svgContent = extractSvgContent(svgData);
        svg->Append(svgContent)->Append(u"\n");
    }
    svg->Append(u"</svg>\n");
    System::IO::File::WriteAllText(outputFile, svg->ToString());
}

String extractSvgContent(String svgData) {
    if (svgData == String::Empty) {
        throw std::invalid_argument("SVG content must not be empty");
    }

    auto openingTagStart = svgData->IndexOf(u"<svg");
    if (openingTagStart < 0) {
        throw std::invalid_argument("SVG opening tag was not found");
    }

    auto openingTagEnd = svgData->IndexOf('>', openingTagStart);
    if (openingTagEnd < 0) {
        throw std::invalid_argument("SVG opening tag is not closed");
    }

    if (svgData->Substring(openingTagStart, openingTagEnd - openingTagStart).TrimEnd()->EndsWith(u"/")) {
        return String::Empty;
    }

    auto closingTagStart = svgData->LastIndexOf(u"</svg>");
    if (closingTagStart < openingTagEnd) {
        throw std::invalid_argument("SVG closing tag was not found");
    }

    return svgData->Substring(openingTagEnd + 1, closingTagStart - openingTagEnd - 1);
}
```

## 保存所选的矢量元素

导出通过集合索引选择的元素（可选地，来自 XForm 布局）。

当请求的元素不存在时，该函数可能不产生任何输出。这些集合索引与基于 1 的页面索引相互独立。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 使用 [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) 访问第 1 页。
1. 检查图形集合是否包含多个元素。
1. 选择索引为 1 的元素。
1. 如果它是 [XFormPlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/xformplacement/)，则在存在时导出其索引为 2 的嵌套元素。
1. 否则，导出所选的 [GraphicElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/) 与 [SaveToSvg()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/)。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>
#include <Aspose.PDF.Cpp/Vector/Model/XFormPlacement.h>

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;
using namespace System;

void ExtractSingleVectorElement(System::String inputFile, System::String outputFile) {
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page = document->get_Pages()->idx_get(1);

    graphicsAbsorber->Visit(page);
    if (graphicsAbsorber->get_Elements()->get_Count() > 1) {
        auto xformPlacement = graphicsAbsorber->get_Elements()->idx_get(1);
        if (xformPlacement->Is(XFormPlacement::Type())) {
            auto placement = System::ExplicitCast<XFormPlacement>(xformPlacement);
            if (placement->get_Elements()->get_Count() > 2) {
                placement->get_Elements()->idx_get(2)->SaveToSvg(outputFile);
            }
        }
        else {
            xformPlacement->SaveToSvg(outputFile);
        }
    }
}
```
