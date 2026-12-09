---
title: "用 C++ 比较 PDF 文档"
linktitle: "对比 PDF"
type: docs
weight: 130
url: /zh/cpp/compare-pdf-documents/
description: "在 C++ 中对比 PDF 页面及整份文档，旁排显示 PDF 输出结果、图形化报告以及 PNG 差异图像。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中查找 PDF 页面与文档差异"
Abstract: "了解如何使用 Aspose.PDF for C++ 对选定页面或整份 PDF 文档进行对比。通过旁排对比、图形化 PDF 报告以及 PNG 图像审查差异。"
---

Aspose.PDF for C++ 提供 API 以对比选定的 PDF 页面或整份文档。使用 [SideBySidePdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/) 处理标记后的页面对，使用 [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) 获取基于图像的差异及图形化 PDF 报告。

下列示例接受输入和输出文件路径。请在运行这些函数前，配置您的项目以包含并链接 Aspose.PDF for C++，并创建输出目录。

## 比对页面并导出差异图像

将每份输入 PDF 的第一页之间的图形差异导出为 PNG 图像。该示例还保存了一个重建的目标图像。

1. 将两份输入 PDF 分别打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 对象。
1. 创建一个 [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/)，并从每份文档中选取第一页。
1. 调用 [GetDifference()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) 以获取一个 [ImagesDifference](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/) 对象。
1. 使用 DifferenceToImage()生成差异图像，其中以红色表示变更内容，以白色作为背景。
1. 将差异图像保存为 PNG。
1. 使用 GetDestinationImage()获取目标图像并保存为 PNG。
1. 使用 Dispose()释放比较结果。

```cpp

#include <iostream>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Comparison/GraphicalComparison/GraphicalPdfComparer.h>
#include <Aspose.PDF.Cpp/Comparison/GraphicalComparison/ImagesDifference.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Comparison;

void ComparePdfWithGetDifferenceMethod(System::String inputFile1, System::String inputFile2,
    System::String diffOutputFile, System::String destinationOutputFile)
{
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto comparer = MakeObject<GraphicalPdfComparer>();
    auto imagesDifference = comparer->GetDifference(document1->get_Pages()->idx_get(1),
        document2->get_Pages()->idx_get(1));

    auto differenceImage = imagesDifference->DifferenceToImage(Color::get_Red(), Color::get_White());
    differenceImage->Save(diffOutputFile, System::Drawing::Imaging::ImageFormat::get_Png());
    auto destinationImage = imagesDifference->GetDestinationImage();
    destinationImage->Save(destinationOutputFile, System::Drawing::Imaging::ImageFormat::get_Png());
    imagesDifference->Dispose();

    std::cout << "Difference images saved to " << diffOutputFile << " and " << destinationOutputFile << std::endl;
}
```

## 并排比较特定页面

比较 PDF 的第一页，并将标记的页面保存到输出 PDF 中。两个输入文档必须至少包含一页。

页面集合索引从 1 开始。更改所选索引以比较另一对页面。以双页视图打开输出，以便并排查看该对页面。

1. 将两份输入 PDF 分别打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 对象。
1. 创建 [SideBySideComparisonOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/)。
1. 启用额外的更改标记，并将 [ComparisonMode](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/) 设置为 IgnoreSpaces。
1. 从每个文档中选择第 1 页。
1. 将选定的页面、输出路径和选项传递给 [SideBySidePdfComparer::Compare()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/compare/)。

```cpp

#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySideComparisonOptions.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySidePdfComparer.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Comparison;

void ComparingSpecificPages(System::String inputFile1, System::String inputFile2, System::String outputFile)
{
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto options = MakeObject<SideBySideComparisonOptions>();
    options->set_AdditionalChangeMarks(true);
    options->set_ComparisonMode(ComparisonMode::IgnoreSpaces);

    SideBySidePdfComparer::Compare(document1->get_Pages()->idx_get(1),
        document2->get_Pages()->idx_get(1), outputFile, options);

    std::cout << "Specific pages comparison saved to " << outputFile << std::endl;
}
```

## 图形化比较完整的 PDF 文档

生成 PDF 报告，突出显示两个文档之间的图形差异。在创建报告前，配置比较灵敏度、高亮颜色和渲染分辨率。

1. 将两份输入 PDF 分别打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 对象。
1. 创建一个 [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/)。
1. 将比较阈值设为 3.0%，并将高亮颜色设为蓝色。
1. 设置分辨率为 300 dpi，并使用 [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)。
1. 使用两个文档及输出文件路径调用 [CompareDocumentsToPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/)。

```cpp

#include <iostream>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <Aspose.PDF.Cpp/Comparison/GraphicalComparison/GraphicalPdfComparer.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Comparison;

void ComparePdfWithCompareDocumentsToPdfMethod(System::String inputFile1, System::String inputFile2,
    System::String outputFile)
{
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto comparer = MakeObject<GraphicalPdfComparer>();
    comparer->set_Threshold(3.0);
    comparer->set_Color(Color::get_Blue());
    comparer->set_Resolution(MakeObject<Devices::Resolution>(300));
    comparer->CompareDocumentsToPdf(document1, document2, outputFile);

    std::cout << "Graphical comparison saved to " << outputFile << std::endl;
}
```

## 逐页并排比较整个文档

逐页比较两个 PDF 文件，并将标记结果保存至单个 PDF 中。输出文件交替包含第一个和第二个文档的页面。

1. 将两份输入 PDF 分别打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 对象。
1. 创建 [SideBySideComparisonOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/)。
1. 启用额外的更改标记，并将 [ComparisonMode](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/) 设置为 IgnoreSpaces。
1. 将两个文档、输出路径及选项传递给 [SideBySidePdfComparer::Compare()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/compare/)。
1. 将生成的 PDF 以双页视图打开，以便并排查看对应页面。

```cpp

#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySideComparisonOptions.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySidePdfComparer.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Comparison;

void ComparingEntireDocuments(System::String inputFile1, System::String inputFile2, System::String outputFile)
{
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto options = MakeObject<SideBySideComparisonOptions>();
    options->set_AdditionalChangeMarks(true);
    options->set_ComparisonMode(ComparisonMode::IgnoreSpaces);

    SideBySidePdfComparer::Compare(document1, document2, outputFile, options);

    std::cout << "Entire document comparison saved to " << outputFile << std::endl;
}
```
