---
title: C++ 中的标记注释
linktitle: 标记注释
type: docs
weight: 30
url: /zh/cpp/markup-annotations/
description: 使用 Aspose.PDF for C++ 在 PDF 文件中添加、检查和删除便签、光标标记以及分组的替换批注。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中向 PDF 添加审阅注释和替换标记
Abstract: 使用 Aspose.PDF for C++ 添加、检查和删除便签、插入标记和分组替换标记。示例展示了如何通过回复属性将删除线与插入标记关联，而不更改底层页面文本。
aliases:
    - "/zh/cpp/sticky-annotations/"
---

使用便签和插入符号标记来审阅 PDF。替换批注将插入符号与分组的删除线结合在一起；它记录审阅标记，而不替换底层页面文本。

这些代码片段保留了示例命名空间和包含文件。它们假设已为 C++ SDK 配置了 Aspose.PDF for C++。打开现有 PDF 的函数通常使用其第一页；请提供包含预期文本、注释或媒体资源的 PDF。坐标取自提供的测试数据，应针对其他文档进行调整。

## 添加插入符号批注

在第 1 页上创建一个插入符批注，配置其标题、主题、标志、颜色和弹出窗口，并保存更新后的 PDF。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 获取第一个 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) 并使用提供的坐标创建一个 [CaretAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/caretannotation/)。
1. 配置示例中显示的注释属性。
1. 通过 [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/) 添加它。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/CaretAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PopupAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Markup {

    void CaretAnnotationsAdd(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto page = document->get_Pages()->idx_get(1);

        auto caretAnnotation = MakeObject<CaretAnnotation>(
            page,
            MakeObject<Rectangle>(299.988, 713.664, 308.708, 720.769, true));
        caretAnnotation->set_Title(u"Aspose User");
        caretAnnotation->set_Subject(u"Inserted text 1");
        caretAnnotation->set_Flags(AnnotationFlags::Print);
        caretAnnotation->set_Color(Color::get_Blue());
        caretAnnotation->set_Popup(MakeObject<PopupAnnotation>(
            page,
            MakeObject<Rectangle>(310, 713, 410, 730, true)));
        page->get_Annotations()->Add(caretAnnotation);

        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Markup
```

## 获取插入符号批注

查找第一页上的插入点注释并打印它们的边界矩形。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 遍历第一页的 [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) 集合。
1. 使用 [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) 过滤注释。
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

namespace WorkingWithAnnotationsExamples::Markup {

void CaretAnnotationsGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    for (auto& annot : page->get_Annotations()) {
        if (annot->get_AnnotationType() == AnnotationType::Caret) {
            std::cout << annot->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Markup
```

## 删除插入符号批注

在第一页收集光标注释，然后删除收集到的对象。在枚举期间，集合不会被修改。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 遍历第一页的 [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) 集合，并按 [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) 进行过滤。
1. 在修改集合之前，收集匹配的注释。
1. 使用 [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/) 删除每个收集的注释。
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

namespace WorkingWithAnnotationsExamples::Markup {

    void CaretAnnotationsDelete(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto page = document->get_Pages()->idx_get(1);

        std::vector<SharedPtr<Annotation>> caretAnnotations;
        for (auto& annot : page->get_Annotations()) {
            if (annot->get_AnnotationType() == AnnotationType::Caret) {
                caretAnnotations.push_back(annot);
            }
        }
        for (auto& annot : caretAnnotations) {
            page->get_Annotations()->Delete(annot);
        }
        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Markup
```

## 添加分组替换标记

创建一个蓝色插入符号和删除线，然后将删除线链接到插入符号作为分组回复。这会记录一个建议的替换，而不更改页面文本。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 创建一个带弹出窗口的 [CaretAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/caretannotation/)。
1. 创建一个 [StrikeOutAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/strikeoutannotation/) 并设置其四点坐标。
1. 将 [InReplyTo](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/markupannotation/set_inreplyto/) 设置为光标，并使用组回复类型。
1. 使用 [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/) 添加注释对象。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <system/array.h>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/CaretAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PopupAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/ReplyType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/StrikeOutAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Markup {

    void ReplaceAnnotationsAdd(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto page = document->get_Pages()->idx_get(1);

        auto caretAnnotation = MakeObject<CaretAnnotation>(
            page,
            MakeObject<Rectangle>(361.246, 727.908, 370.081, 735.107, true));
        caretAnnotation->set_Flags(AnnotationFlags::Print);
        caretAnnotation->set_Subject(u"Inserted text 2");
        caretAnnotation->set_Title(u"Aspose User");
        caretAnnotation->set_Color(Color::get_Blue());
        caretAnnotation->set_Popup(MakeObject<PopupAnnotation>(
            page,
            MakeObject<Rectangle>(310, 713, 410, 730, true)));

        auto strikeoutAnnotation = MakeObject<StrikeOutAnnotation>(
            page,
            MakeObject<Rectangle>(318.407, 727.826, 368.916, 740.098, true));
        strikeoutAnnotation->set_Color(Color::get_Blue());
        strikeoutAnnotation->set_QuadPoints(MakeArray<SharedPtr<Point>>({
                MakeObject<Point>(321.66, 739.416),
                MakeObject<Point>(365.664, 739.416),
                MakeObject<Point>(321.66, 728.508),
                MakeObject<Point>(365.664, 728.508)
            }));
        strikeoutAnnotation->set_Subject(u"Cross-out");
        strikeoutAnnotation->set_InReplyTo(caretAnnotation);
        strikeoutAnnotation->set_ReplyType(ReplyType::Group);

        page->get_Annotations()->Add(caretAnnotation);
        page->get_Annotations()->Add(strikeoutAnnotation);

        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Markup
```

## 获取分组替换标记

检查第一页上的删除线注释，仅在注释具有 InReplyTo 目标且 Group 回复类型时打印矩形。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 按 [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) 过滤注释，并将删除线转换为 [StrikeOutAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/strikeoutannotation/)。
1. 检查 [MarkupAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/markupannotation/) 回复属性并打印匹配的矩形。

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/ReplyType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/StrikeOutAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Markup {

void ReplaceAnnotationsGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    for (auto& annot : page->get_Annotations()) {
        if (annot->get_AnnotationType() == AnnotationType::StrikeOut) {
            auto sa = ExplicitCast<StrikeOutAnnotation>(annot);
            if (sa->get_InReplyTo() != nullptr && sa->get_ReplyType() == ReplyType::Group) {
                std::cout << "Replace annotation rect: " << sa->get_Rect()->ToString() << std::endl;
            }
        }
    }
}

} // namespace WorkingWithAnnotations::Markup
```

## 删除删除线注释

收集并删除第一页上的所有删除线注释。此功能不限制删除仅针对分组的替换标记，也不显式移除插入符号。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 遍历第一页的 [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) 集合，并按 [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) 进行过滤。
1. 在修改集合之前，收集匹配的注释。
1. 使用 [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/) 删除每个收集的注释。
1. 将结果保存为 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <vector>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/StrikeOutAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Markup {

    void ReplaceAnnotationsDelete(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto page = document->get_Pages()->idx_get(1);

        std::vector<SharedPtr<StrikeOutAnnotation>> replaceAnnotations;
        for (auto& annot : page->get_Annotations()) {
            if (annot->get_AnnotationType() == AnnotationType::StrikeOut) {
                replaceAnnotations.push_back(ExplicitCast<StrikeOutAnnotation>(annot));
            }
        }
        for (auto& annot : replaceAnnotations) {
            page->get_Annotations()->Delete(annot);
        }
        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Markup
```

## 添加文本注释

在第 1 页上创建文本注释，配置其标题、主题、内容、标志、颜色、图标、是否展开、弹出窗口，并保存更新后的 PDF。注释文本将严格按照提供的示例逐字保留。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 获取第一个 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) 并使用提供的坐标创建一个 [TextAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/textannotation/)。
1. 配置示例中显示的注释属性。
1. 通过 [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/) 添加。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PopupAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/TextAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/TextIcon.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Markup {

void TextAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto textAnnotation = MakeObject<TextAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(299.988, 613.664, 428.708, 680.769, true));
    textAnnotation->set_Title(u"Aspose User");
    textAnnotation->set_Subject(u"Sticky Note");
    textAnnotation->set_Contents(u"This is a text annotation added by Aspose.PDF for Java");
    textAnnotation->set_Flags(AnnotationFlags::Print);
    textAnnotation->set_Color(Color::get_Blue());
    textAnnotation->set_Icon(TextIcon::Help);

    auto popup = MakeObject<PopupAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(428.708, 613.664, 528.708, 713.664, true));
    popup->set_Open(true);
    textAnnotation->set_Popup(popup);

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(textAnnotation, false);
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Markup
```

## 获取文本注释

在第一页查找文本注释并打印它们的边界矩形。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 遍历第一页的 [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) 集合。
1. 使用 [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) 过滤注释。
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

namespace WorkingWithAnnotationsExamples::Markup {

    void TextAnnotationGet(System::String inputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
            if (annotation->get_AnnotationType() == AnnotationType::Text) {
                std::cout << annotation->get_Rect()->ToString() << std::endl;
            }
        }
    }

} // namespace WorkingWithAnnotations::Markup
```

## 删除文本注释

在第一页收集文本注释，然后删除收集的对象。在枚举期间，集合未被修改。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 遍历第一页的 [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) 集合，并按 [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) 进行过滤。
1. 在修改集合之前，收集匹配的注释。
1. 使用 [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/) 删除每个已收集的注释。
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

namespace WorkingWithAnnotationsExamples::Markup {

void TextAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Text) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Markup
```
