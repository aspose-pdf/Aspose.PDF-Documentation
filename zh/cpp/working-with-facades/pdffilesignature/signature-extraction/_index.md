---
title: "在 C++ 中提取签名"
linktitle: "签名提取"
type: docs
weight: 50
url: /zh/cpp/signature-extraction/
description: "在 C++ 中使用 Aspose.PDF 中的 PdfFileSignature 门面提取签名。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 PdfFileSignature 门面进行签名提取"
Abstract: "提取首个签名的证书并将其复制到 outputFile。"
---

为此任务使用 [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)。以下示例保留原始 C++ 代码和 API 参考步骤。

## 提取签名证书

提取首个签名的证书并将其复制到 outputFile。

1. 创建 [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [PdfFileSignature::GetSignatureNames()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/getsignaturenames/) 读取签名标识符。
1. 使用 [PdfFileSignature::ExtractCertificate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/extractcertificate/) 提取证书流。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/Facades/SignatureName.h>
#include <system/collections/ilist.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSignature
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractSignatureCertificate(String inputFile, String outputFile)
{
    auto pdfSignature = MakeObject<PdfFileSignature>();
    pdfSignature->BindPdf(inputFile);
    auto signatureName = pdfSignature->GetSignatureNames()->idx_get(0);
    auto inputStream = pdfSignature->ExtractCertificate(signatureName);
    auto outputStream = System::IO::File::Create(outputFile);

    inputStream->CopyTo(outputStream);
}
} // namespace Facades::Examples::PDF_FileSignature
```
