---
title: "C++ 中的文本批注"
linktitle: "文本批注"
type: docs
weight: 10
url: /zh/cpp/text-based-annotations/
description: "使用 Aspose.PDF for C++ 在 PDF 文件中创建、检查和删除自由文本、高亮、删除线、波浪线和下划线批注。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 C++ 创建和提取 PDF 文本标记。"
Abstract: "使用 Aspose.PDF for C++ 创建、检查和删除自由文本、高亮、删除线、波浪线和下划线批注。附加示例设置下划线四边形点、提取标记文本和片段、按标题过滤下划线，并将下划线扁平化为页面内容。"
---

示例涵盖第一 PDF 页面上的自由文本和文本标记，包括下划线四边形、标记文本提取、按作者标题过滤以及扁平化。

示例保留了示例命名空间和包含文件。它们假设 Aspose.PDF for C++ SDK 已配置。通常用于打开现有 PDF 的函数使用其第一页；提供包含预期文本、批注或媒体资源的 PDF。坐标取自随附的示例文件，并应根据其他文档进行调整。

## 添加自由文本批注

在第 1 页创建一个自由文本批注，配置其标题、颜色，并保存更新的 PDF。此示例配置了批注的外观和标题，但未设置内容。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 获取第一个 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)，并使用提供的坐标创建一个 [FreeTextAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/freetextannotation/)。
1. 配置示例中显示的批注属性。
1. 通过 [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/) 添加它。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/FreeTextAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DefaultAppearance.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

    void FreeTextAnnotationAdd(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto freeTextAnnotation = MakeObject<FreeTextAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(299, 713, 308, 720, true),
            MakeObject<DefaultAppearance>());
        freeTextAnnotation->set_Title(u"Aspose User");
        freeTextAnnotation->set_Color(Color::get_LightGreen());

        document->get_Pages()->idx_get(1)->get_Annotations()->Add(freeTextAnnotation);
        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Text
```

## 获取自由文本批注

在第一页查找自由文本批注并打印其边界矩形。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 遍历第一页 [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) 集合。
1. 使用 [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) 过滤批注。
1. 读取匹配的 [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) 矩形并打印它们。

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void FreeTextAnnotationGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::FreeText) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Text
```

## 删除自由文本批注

收集第一页上的自由文本批注，然后删除收集到的对象。在枚举期间，集合不会被修改。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 遍历第一页 [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) 集合，并按 [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) 进行筛选。
1. 在修改集合之前收集匹配的批注。
1. 使用 [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/) 删除每个已收集的批注。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <vector>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void FreeTextAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::FreeText) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## 添加高亮批注

在第 1 页创建一个高亮批注，并保存更新的 PDF。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 获取第一个 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)，并使用提供的坐标创建一个 [HighlightAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/highlightannotation/)。
1. 配置示例中显示的批注属性。
1. 通过 [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/) 添加它。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/HighlightAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextHighlightAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto highlightAnnotation = MakeObject<HighlightAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(300, 750, 320, 770, true));

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(highlightAnnotation);
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## 获取高亮批注

在第一页查找高亮批注并打印其边界矩形。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 遍历第一页 [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) 集合。
1. 使用 [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) 过滤批注。
1. 读取匹配的 [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) 矩形并打印它们。

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextHighlightAnnotationGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Highlight) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Text
```

## 删除高亮批注

收集第一页上的高亮批注，然后删除收集到的对象。在枚举过程中，集合不会被修改。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 遍历第一页 [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) 集合，并按 [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) 进行筛选。
1. 在修改集合之前收集匹配的批注。
1. 使用 [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/) 删除每个已收集的批注。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <vector>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextHighlightAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Highlight) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## 添加波浪线批注

在第 1 页创建波浪线批注，配置其标题、颜色并保存更新的 PDF。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 获取第一个 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)，并使用提供的坐标创建一个 [SquigglyAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/squigglyannotation/)。
1. 配置示例中显示的批注属性。
1. 通过 [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/) 添加它。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/SquigglyAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextSquigglyAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto squigglyAnnotation = MakeObject<SquigglyAnnotation>(
            page,
            MakeObject<Rectangle>(67, 317, 261, 459, true));
    squigglyAnnotation->set_Title(u"John Smith");
    squigglyAnnotation->set_Color(Color::get_Blue());

    page->get_Annotations()->Add(squigglyAnnotation);
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## 获取波浪线批注

在第一页查找波浪线批注并打印其边界矩形。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 遍历第一页 [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) 集合。
1. 使用 [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) 过滤批注。
1. 读取匹配的 [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) 矩形并打印它们。

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextSquigglyAnnotationGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Squiggly) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Text
```

## 删除波浪线批注

收集第一页上的波浪线批注，然后删除已收集的对象。在枚举期间，集合不会被修改。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 遍历第一页 [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) 集合，并按 [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) 进行筛选。
1. 在修改集合之前收集匹配的批注。
1. 使用 [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/) 删除每个已收集的批注。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <vector>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextSquigglyAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Squiggly) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## 添加删除线批注

在第 1 页创建删除线批注，配置其标题、主题、标志、颜色并保存更新的 PDF。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 获取第一个 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)，并使用提供的坐标创建一个 [StrikeOutAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/strikeoutannotation/)。
1. 配置示例中显示的批注属性。
1. 通过 [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/) 添加它。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/StrikeOutAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextStrikeoutAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto strikeoutAnnotation = MakeObject<StrikeOutAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(299.988, 713.664, 308.708, 720.769, true));
    strikeoutAnnotation->set_Title(u"Aspose User");
    strikeoutAnnotation->set_Subject(u"Inserted text 1");
    strikeoutAnnotation->set_Flags(AnnotationFlags::Print);
    strikeoutAnnotation->set_Color(Color::get_Blue());

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(strikeoutAnnotation);
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## 获取删除线批注

在第一页查找删除线批注并打印其边界矩形。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 遍历第一页 [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) 集合。
1. 使用 [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) 过滤批注。
1. 读取匹配的 [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) 矩形并打印它们。

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextStrikeoutAnnotationGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::StrikeOut) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Text
```

## 删除删除线批注

收集第一页上的删除线批注，然后删除已收集的对象。在枚举过程中，集合不会被修改。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 遍历第一页 [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) 集合，并按 [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) 进行筛选。
1. 在修改集合之前收集匹配的批注。
1. 使用 [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/) 删除每个已收集的批注。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <vector>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextStrikeoutAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::StrikeOut) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## 添加下划线批注

在第 1 页创建一个下划线批注，配置其标题、主题、标志、颜色，并保存更新的 PDF。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 获取第一个 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)，并使用提供的坐标创建一个 [UnderlineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/underlineannotation/)。
1. 配置示例中显示的批注属性。
1. 通过 [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/) 添加它。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/UnderlineAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextUnderlineAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto underlineAnnotation = MakeObject<UnderlineAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(299.988, 713.664, 308.708, 720.769, true));
    underlineAnnotation->set_Title(u"Aspose User");
    underlineAnnotation->set_Subject(u"Inserted Underline 1");
    underlineAnnotation->set_Flags(AnnotationFlags::Print);
    underlineAnnotation->set_Color(Color::get_Blue());

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(underlineAnnotation);
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## 获取下划线批注

在第一页查找下划线批注并打印其边界矩形。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 遍历第一页 [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) 集合。
1. 使用 [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) 过滤批注。
1. 读取匹配的 [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) 矩形并打印它们。

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextUnderlineAnnotationGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Underline) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Text
```

## 删除下划线批注

收集第一页上的下划线批注，然后删除收集到的对象。在枚举过程中，集合不会被修改。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 遍历第一页 [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) 集合，并按 [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) 进行筛选。
1. 在修改集合之前收集匹配的批注。
1. 使用 [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/) 删除每个已收集的批注。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <vector>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextUnderlineAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Underline) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## 根据标题删除下划线

收集并仅删除标题等于 "Aspose User" 的下划线批注。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 根据 [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) 进行筛选，并将匹配项转换为 [UnderlineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/underlineannotation/)。
1. 检查 [MarkupAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/markupannotation/) 标题并收集匹配的下划线。
1. 使用 [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/) 删除已收集的批注。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <vector>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/UnderlineAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextUnderlineByTitleDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<UnderlineAnnotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Underline) {
            auto ua = ExplicitCast<UnderlineAnnotation>(annotation);
            if (ua->get_Title() == u"Aspose User") {
                toDelete.push_back(ua);
            }
        }
    }
    for (auto ua : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(ua);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## 添加并合并一个下划线

创建一个蓝色下划线并将其合并到页面内容中。合并后，它将不再是可编辑的下划线批注。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 创建并配置 [UnderlineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/underlineannotation/)。
1. 使用 [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/) 添加它。
1. 调用 [Annotation::Flatten()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/flatten/)。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/UnderlineAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextUnderlineFlattenAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto underlineAnnotation = MakeObject<UnderlineAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(299.988, 713.664, 308.708, 720.769, true));
    underlineAnnotation->set_Title(u"Aspose User");
    underlineAnnotation->set_Subject(u"Inserted Underline to Flatten");
    underlineAnnotation->set_Flags(AnnotationFlags::Print);
    underlineAnnotation->set_Color(Color::get_Blue());

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(underlineAnnotation);
    underlineAnnotation->Flatten();

    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## 获取下划线文本片段

获取第 1 页上带有下划线批注的文本片段，并打印每个片段的文本。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 将匹配的批注转换为 [UnderlineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/underlineannotation/)。
1. 调用 [GetMarkedTextFragments()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/textmarkupannotation/getmarkedtextfragments/) 并读取每个 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)。

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/UnderlineAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

    void TextUnderlineMarkedFragmentsGet(System::String inputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
            if (annotation->get_AnnotationType() == AnnotationType::Underline) {
                auto ua = ExplicitCast<UnderlineAnnotation>(annotation);
                for (auto fragment : ua->GetMarkedTextFragments()) {
                    std::cout << "Fragment text: " << fragment->get_Text() << std::endl;
                }
            }
        }
    }

} // namespace WorkingWithAnnotations::Text
```

## 获取下划线文本

过滤第 1 页上的下划线批注，并打印每个批注覆盖的文本。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 按 [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) 过滤，并将每个匹配项转换为 [UnderlineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/underlineannotation/)。
1. 调用 [GetMarkedText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/textmarkupannotation/getmarkedtext/) 并打印返回的文本。

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/UnderlineAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextUnderlineMarkedTextGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Underline) {
            auto ua = ExplicitCast<UnderlineAnnotation>(annotation);
            std::cout << "Marked text: " << ua->GetMarkedText() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Text
```

## 添加一个具有四点的下划线

创建一个蓝色可打印的下划线，并显式设置来自批注矩形的四个四点。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 创建一个 [UnderlineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/underlineannotation/) 并配置其标题、主题、打印标志和颜色。
1. 通过 [TextMarkupAnnotation::set_QuadPoints()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/textmarkupannotation/set_quadpoints/) 设置四边形。
1. 添加带有 [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/) 的批注对象。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <system/array.h>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/UnderlineAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextUnderlineWithQuadPointsAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto rect = MakeObject<Rectangle>(299.988, 713.664, 308.708, 720.769, true);
    auto underlineAnnotation = MakeObject<UnderlineAnnotation>(
            document->get_Pages()->idx_get(1), rect);
    underlineAnnotation->set_Title(u"Aspose User");
    underlineAnnotation->set_Subject(u"Inserted Underline with Quad Points");
    underlineAnnotation->set_Flags(AnnotationFlags::Print);
    underlineAnnotation->set_Color(Color::get_Blue());
    underlineAnnotation->set_QuadPoints(MakeArray<SharedPtr<Point>>({
            MakeObject<Point>(rect->get_LLX(), rect->get_LLY()),
            MakeObject<Point>(rect->get_URX(), rect->get_LLY()),
            MakeObject<Point>(rect->get_URX(), rect->get_URY()),
            MakeObject<Point>(rect->get_LLX(), rect->get_URY())
    }));

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(underlineAnnotation);
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```
