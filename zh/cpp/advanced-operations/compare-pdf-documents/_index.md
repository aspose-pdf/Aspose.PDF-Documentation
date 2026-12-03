---
title: 在 C++ 中比较 PDF 文档
linktitle: 比较 PDF
type: docs
weight: 130
url: /zh/cpp/compare-pdf-documents/
description: 在 C++ 中比较 PDF 页面和整个文档，提供并排 PDF 输出、图形报告和 PNG 差异图像。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中查找 PDF 页面和文档差异
Abstract: 了解如何使用 Aspose.PDF for C++ 对选定页面或整个 PDF 文档进行比较。使用并排比较、图形 PDF 报告和 PNG 图像来审查差异。
---

Aspose.PDF for C++ 提供用于比较选定 PDF 页面或整个文档的 API。使用 [SideBySidePdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/) 进行标记页面对的比较，使用 [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) 获取基于图像的差异和图形 PDF 报告。

以下示例接受输入和输出文件路径。配置项目以包含并链接 Aspose.PDF for C++，并在运行函数之前创建输出目录。

## 比较页面并导出差异图像

将每个输入 PDF 的首页之间的图形差异导出为 PNG 图像。示例还会保存重建的目标图像。

1. 将两个输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 对象打开。
1. 创建一个 [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) 并从每个文档中选择第 1 页。
1. 调用 [GetDifference()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) 以获取一个 [ImagesDifference](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/) 对象。
1. 使用 DifferenceToImage() 生成差异图像，使用红色表示更改，白色表示背景。
1. 将差异图像保存为 PNG。
1. 使用 GetDestinationImage() 获取目标图像并将其保存为 PNG。
1. 使用 Dispose() 释放比较结果。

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

比较每个 PDF 的首页，并将标记的页面保存到输出 PDF 中。两个输入文档必须至少包含一页。

页面集合的索引从 1 开始。更改所选索引以比较另一对页面。以双页视图打开输出，以并排检查该对页面。

1. 将两个输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 对象。
1. 创建 [SideBySideComparisonOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/)。
1. 启用额外的更改标记并将 [ComparisonMode](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/) 设置为 IgnoreSpaces。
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

## 以图形方式比较完整的 PDF 文档

生成一份 PDF 报告，突出显示两个文档之间的图形差异。在创建报告之前，配置比较灵敏度、突出显示颜色和渲染分辨率。

1. 将两个输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 对象。
1. 创建一个 [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/).。
1. 将比较阈值设置为 3.0% 并将突出显示颜色设置为蓝色。
1. 使用 [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/) 设置 300 dpi 的分辨率。
1. 使用两个文档和输出文件路径调用 [CompareDocumentsToPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/)。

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

## 并排比较整个文档

逐页比较两个 PDF 文件，并将标记的结果保存为一个 PDF。输出交替显示来自第一和第二文档的页面。

1. 将两个输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 对象。
1. 创建 [SideBySideComparisonOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/)。
1. 启用额外的更改标记，并将 [ComparisonMode](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/) 设置为 IgnoreSpaces。
1. 将两个文档、输出路径和选项传递给 [SideBySidePdfComparer::Compare()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/compare/)。
1. 以双页视图打开生成的 PDF，以并排查看对应的页面。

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
