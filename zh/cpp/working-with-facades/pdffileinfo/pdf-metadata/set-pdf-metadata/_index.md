---
title: "在 C++ 中设置 PDF 元数据"
linktitle: "设置 PDF 元数据"
type: docs
weight: 50
url: /zh/cpp/set-pdf-metadata/
description: "在 C++ 中通过 PdfFileInfo 门面在 Aspose.PDF 中设置 PDF 元数据。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "结合 PdfFileInfo 外观设置 PDF 元数据"
Abstract: "设置标准文档信息及自定义 CustomKey 值。"
---

为此任务使用 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)。以下示例保留原始 C++ 代码和 API 参考步骤。

## 设置 PDF 元数据

设置标准文档信息及自定义 CustomKey 值。

1. 使用输入 PDF 的路径创建 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)。
1. 使用示例值通过 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) 设置主题。
1. 使用示例值通过 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) 设置标题。
1. 使用示例值通过 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) 设置关键词。
1. 通过 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) 设置创建者，使用示例值。
1. 使用 [PdfFileInfo::SetMetaInfo()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/setmetainfo/) 设置自定义元数据。
1. 使用 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Save()` 保存生成的 PDF。
1. 使用 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()` 关闭 facade。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileInfo
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SetPdfMetadata(String inputFile, String outputFile)
{
    auto pdfInfo = MakeObject<PdfFileInfo>(inputFile);
    pdfInfo->set_Subject(u"Aspose PDF for C++");
    pdfInfo->set_Title(u"Aspose PDF for C++");
    pdfInfo->set_Keywords(u"Aspose, PDF, C++");
    pdfInfo->set_Creator(u"Aspose Team");
    pdfInfo->SetMetaInfo(u"CustomKey", u"CustomValue");
    pdfInfo->Save(outputFile);
    pdfInfo->Close();
}
} // namespace Facades::Examples::PDF_FileInfo
```
