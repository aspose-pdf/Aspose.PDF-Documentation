---
title: "在 C++ 中拆分 PDF 文件"
linktitle: "拆分 PDF 文件"
type: docs
weight: 60
url: /zh/cpp/split-pdf/
description: "在 C++ 中使用 Aspose.PDF 将 PDF 拆分为独立的单页文件。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中将 PDF 的每一页导出为单独文件"
Abstract: "了解如何使用 Aspose.PDF for C++ 将 PDF 拆分为独立的单页文档。将每一页源内容复制到新文档中，并以唯一文件名保存，同时在继续处理过程中报告页面错误。"
---

将 PDF 的每一页导出为其独立文件，以供审阅或进一步处理。

## 将 PDF 拆分为单页文件

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 从索引 1 开始，遍历 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)。
1. 为每一页创建一个空的 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用 [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) 将源页面复制到新文档中。
1. 使用唯一名称（例如 page_1.pdf）通过 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存每个文档。
1. 报告任何页面处理错误，并继续处理其余页面。

```cpp
#include <system/io/path.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocument(String inputFile, String outputDir) {
    auto document = MakeObject<Document>(inputFile);
    try {
        
        for (int pageCount = 1; pageCount <= document->get_Pages()->get_Count(); pageCount++) {
            auto newDocument = MakeObject<Document>();
            try {
                auto page = document->get_Pages()->idx_get(pageCount);
                newDocument->get_Pages()->CopyPage(page);
                auto outputFile = System::IO::Path::Combine(outputDir, System::String::Format(u"page_{0}.pdf", pageCount));
                newDocument->Save(outputFile);
            }
            catch (std::exception& e) {
                std::cerr << e.what();
            }            
        }
    }
    catch (std::exception& e) {
        std::cerr << e.what();
    }
}
```
