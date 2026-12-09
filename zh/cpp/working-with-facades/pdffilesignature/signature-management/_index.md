---
title: "C++ 中的签名管理"
linktitle: "签名管理"
type: docs
weight: 80
url: /zh/cpp/signature-management/
description: "使用 Aspose.PDF 中的 PdfFileSignature 外观在 C++ 中进行签名管理。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 PdfFileSignature 门面进行签名管理"
Abstract: "移除首个签名并保存修改后的 PDF。"
---

为此任务使用 [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)。以下示例保留原始 C++ 代码和 API 参考步骤。

## 移除签名

移除首个签名并保存修改后的 PDF。

1. 创建 [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [PdfFileSignature::GetSignatureNames()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/getsignaturenames/) 读取签名标识符。
1. 使用 [PdfFileSignature::RemoveSignature()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/removesignature/) 移除所选签名。
1. 使用 [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)::`Save()` 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/Facades/SignatureName.h>
#include <system/collections/ilist.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSignature
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void RemoveSignature(String inputFile, String outputFile)
{
    auto pdfSignature = MakeObject<PdfFileSignature>();
    pdfSignature->BindPdf(inputFile);
    auto signatureName = pdfSignature->GetSignatureNames()->idx_get(0);
    pdfSignature->RemoveSignature(signatureName);
    pdfSignature->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileSignature
```
