---
title: 在 C++ 中导入和导出批注
linktitle: 导入和导出批注
type: docs
weight: 80
url: /zh/cpp/import-export-annotations/
description: 使用 Aspose.PDF for C++ 将源 PDF 的第一页的批注复制到新的 PDF 文档中。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中在文档之间转移 PDF 批注
Abstract: 了解如何使用 Aspose.PDF for C++ 将现有 PDF 的第一页批注复制到新的 PDF 文档中。示例创建一个目标页面，使用 AnnotationCollection::Add 添加每个源批注，并保存结果。
---

Aspose.PDF for C++ 允许您通过页面的 Annotations 集合在 PDF 文档之间转移批注。以下示例将现有 PDF 的第一页批注复制到新文档的一个页面中。

## 将注释从一个 PDF 复制到另一个 PDF

ImportExport 函数接受源 PDF 路径和输出 PDF 路径。它创建一个空白的目标页面，并使用 Add(annot, true) 复制源注释。true 参数表示要复制注释而不是移动。

此示例仅转移注释。源页面的文本、图像和其他页面内容不会被复制。输入的 PDF 必须至少包含一页。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开源 PDF。
1. 创建一个目标 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用 [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) 将 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) 添加到目标文档中。
1. 通过 [PageCollection::idx_get()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/idx_get/) 获取第一源页面。
1. 遍历源页面 [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) 集合。
1. 使用 [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/), 将每个注释复制到目标页面，传递 true 作为 isCopy 参数。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存目标 PDF。

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::ImportExport {

    void ImportExport(System::String inputFile, System::String outputFile)
    {
        auto sourceDocument = MakeObject<Document>(inputFile);
        auto destinationDocument = MakeObject<Document>();
        auto page = destinationDocument->get_Pages()->Add();
        for (auto& annot : sourceDocument->get_Pages()->idx_get(1)->get_Annotations()) {
            page->get_Annotations()->Add(annot, true);
        }
        destinationDocument->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::ImportExport
```
