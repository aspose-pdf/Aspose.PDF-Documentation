---
title: "获取 C++ 中的 PDF 版本"
linktitle: "获取 PDF 版本"
type: docs
weight: 20
url: /zh/cpp/get-pdf-version/
description: "在 C++ 中使用 Aspose.PDF 中的 PdfFileInfo 外观获取 PDF 版本。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 PdfFileInfo 外观获取 PDF 版本"
Abstract: "打印 PDF 版本。"
---

为此任务使用 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)。以下示例保留原始 C++ 代码和 API 参考步骤。

## 获取 PDF 版本

打印 PDF 版本。

1. 使用输入 PDF 的路径创建 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)。
1. 使用 [PdfFileInfo::GetPdfVersion()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpdfversion/) 读取 PDF 版本。
1. 使用 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()` 关闭 facade。
1. 打印示例中显示的结果或诊断信息。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_FileInfo
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetPdfVersion(String inputFile)
{
    auto pdfInfo = MakeObject<PdfFileInfo>(inputFile);
    std::cout << std::endl;
    std::cout << String(u"PDF Version: ") << pdfInfo->GetPdfVersion() << std::endl;
    pdfInfo->Close();
}
} // namespace Facades::Examples::PDF_FileInfo
```
