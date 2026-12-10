---
title: 在 C++ 中从开头拆分 PDF
linktitle: 从开头拆分 PDF
type: docs
weight: 10
url: /zh/cpp/split-pdf-from-beginning/
description: 在 C++ 中使用 Aspose.PDF 的 PdfFileEditor 外观从开头拆分 PDF。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 PdfFileEditor 外观从开头拆分 PDF
Abstract: 将前三页写入新 PDF。
---

在此任务中使用 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)。以下示例保留原始 C++ 代码和 API 参考步骤。

## 从开头拆分 PDF

将前三页写入新 PDF。

1. 创建 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)。
1. 使用 [PdfFileEditor::SplitFromFirst()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/splitfromfirst/) 写入第一页范围。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SplitPdfFromBeginning(String inputFile, String outputFile)
{
    auto pdfFileEditor = MakeObject<PdfFileEditor>();
    pdfFileEditor->SplitFromFirst(inputFile, 3, outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
