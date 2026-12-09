---
title: "C++ 中的安全批注"
linktitle: "安全批注"
type: docs
weight: 75
url: /zh/cpp/security-annotations/
description: "使用 Aspose.PDF for C++ 在 PDF 文件中标记文本和图像区域进行删除，并应用现有的删除批注。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "标记 PDF 内容并在 C++ 中应用删除"
Abstract: "学习如何标记匹配的文本和选定的图像区域以进行删除操作，使用 Aspose.PDF for C++。单独的示例区分了保存删除标记与调用 Redact() 来应用现有删除操作在第一页的情况。"
---

删除操作包含两个阶段：标记内容和应用删除。MarkTextRedaction 和 RedactArea 会保存删除批注而不调用 Redact()。ApplyRedaction 会应用第一页上的现有删除操作。

MarkTextRedaction 会在所有页面上进行搜索，而 ApplyRedaction 仅处理第一页。要在其他页面上应用删除操作，需要扩展该迭代。

示例保留了示例命名空间和包含文件。它们假设 Aspose.PDF for C++ SDK 已配置。通常用于打开现有 PDF 的函数使用其第一页；提供包含预期文本、批注或媒体资源的 PDF。坐标取自随附的示例文件，并应根据其他文档进行调整。

## 应用现有删除操作

收集第一页上的删除批注，并在保存前逐个应用。当调用 Redact() 时，已标记的内容将被移除。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 通过 [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) 过滤第一页的批注。
1. 收集匹配项作为 [RedactionAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/redactionannotation/) 对象。
1. 在每个收集的批注上调用 [Redact()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/redactionannotation/redact/)。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <vector>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/RedactionAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Security {

void ApplyRedaction(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<RedactionAnnotation>> redactionAnnotations;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Redaction) {
            redactionAnnotations.push_back(ExplicitCast<RedactionAnnotation>(annotation));
        }
    }
    for (auto redactionAnnotation : redactionAnnotations) {
        redactionAnnotation->Redact();
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Security
```

## 标记待删除的文本

使用作为 searchTerm 的正则表达式搜索所有页面。添加带有重复 REDACTED 覆盖的删除批注；此功能不会实际应用删除。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用 searchTerm 创建一个 [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/)，并启用通过 [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/) 提供的正则表达式。
1. 在文档页面中搜索并获取匹配的文本矩形。
1. 为每个匹配项创建一个 [RedactionAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/redactionannotation/)，并配置其叠加层和颜色。
1. 使用 [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/) 添加批注。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/RedactionAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Security {

void MarkTextRedaction(System::String inputFile, System::String outputFile, System::String searchTerm)
{
    auto document = MakeObject<Document>(inputFile);
    auto textFragmentAbsorber = MakeObject<TextFragmentAbsorber>(searchTerm);
    auto textSearchOptions = MakeObject<TextSearchOptions>(true);
    textFragmentAbsorber->set_TextSearchOptions(textSearchOptions);
    document->get_Pages()->Accept(textFragmentAbsorber);

    for (auto textFragment : textFragmentAbsorber->get_TextFragments()) {
        auto page = textFragment->get_Page();
        auto redactionAnnotation = MakeObject<RedactionAnnotation>(page, textFragment->get_Rectangle());
        redactionAnnotation->set_FillColor(Color::get_Gray());
        redactionAnnotation->set_BorderColor(Color::get_Red());
        redactionAnnotation->set_Color(Color::get_White());
        redactionAnnotation->set_OverlayText(u"REDACTED");
        redactionAnnotation->set_TextAlignment(HorizontalAlignment::Center);
        redactionAnnotation->set_Repeat(true);
        page->get_Annotations()->Add(redactionAnnotation, true);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Security
```

## 标记一个用于遮蔽的图像区域

定位第一页上的第二个图像位置并标记其遮蔽矩形。至少需要存在两个图像位置。尽管其名称如此，此功能并不会调用 Redact()。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用 [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/) 访问第一页。
1. 获取第二个 [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/) 矩形。
1. 创建并配置一个 [RedactionAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/redactionannotation/)。
1. 通过 [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/) 添加它。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/RedactionAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Security {

void RedactArea(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto imagePlacementAbsorber = MakeObject<ImagePlacementAbsorber>();
    auto page = document->get_Pages()->idx_get(1);
    page->Accept(imagePlacementAbsorber);

    auto targetRect = imagePlacementAbsorber->get_ImagePlacements()->idx_get(2)->get_Rectangle();
    auto redactionAnnotation = MakeObject<RedactionAnnotation>(page, targetRect);
    redactionAnnotation->set_FillColor(Color::get_Gray());
    redactionAnnotation->set_BorderColor(Color::get_Red());
    redactionAnnotation->set_Color(Color::get_White());
    redactionAnnotation->set_OverlayText(u"REDACTED");
    redactionAnnotation->set_TextAlignment(HorizontalAlignment::Center);
    redactionAnnotation->set_Repeat(true);

    page->get_Annotations()->Add(redactionAnnotation, true);
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Security
```
