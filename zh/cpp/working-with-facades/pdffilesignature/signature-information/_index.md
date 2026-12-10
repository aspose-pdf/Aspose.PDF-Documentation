---
title: C++ 中的签名信息
linktitle: 签名信息
type: docs
weight: 60
url: /zh/cpp/signature-information/
description: 使用 Aspose.PDF 中的 PdfFileSignature 外观的 C++ 签名信息。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 PdfFileSignature 外观的签名信息
Abstract: 列出签名名称并打印第一个签名的签署者、日期、原因和地点。
---

使用 [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) 完成此任务。下面的示例保留原始的 C++ 代码和 API 参考步骤。

## 获取签名信息

列出签名名称并打印第一个签名的签署者、日期、原因和地点。

1. 创建 [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)。
1. 将 PDF 输入与 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) 绑定。
1. 使用 [PdfFileSignature::GetSignatureNames()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/getsignaturenames/) 读取签名标识符。
1. 使用 [PdfFileSignature::GetSignNames()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/getsignnames/) 列出签名名称。
1. 使用 [PdfFileSignature::GetSignerName()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/getsignername/) 读取签署者姓名。
1. 使用 [PdfFileSignature::GetDateTime()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/getdatetime/) 读取签署日期。
1. 使用 [PdfFileSignature::GetReason()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/getreason/) 读取签署原因。
1. 使用 [PdfFileSignature::GetLocation()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/getlocation/) 读取签署地点。
1. 打印示例中显示的结果或诊断信息。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/Facades/SignatureName.h>
#include <iostream>
#include <system/collections/ilist.h>
#include <system/date_time.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSignature
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetSignatureInformation(String inputFile)
{
    auto pdfSignature = MakeObject<PdfFileSignature>();
    pdfSignature->BindPdf(inputFile);
    auto signatureName = pdfSignature->GetSignatureNames()->idx_get(0);
    for (const auto &name : pdfSignature->GetSignNames())
        std::cout << "Signature Name: " << name << std::endl;
    std::cout << "Signer: " << pdfSignature->GetSignerName(signatureName) << std::endl;
    std::cout << "Date: " << pdfSignature->GetDateTime(signatureName).ToString() << std::endl;
    std::cout << "Reason: " << pdfSignature->GetReason(signatureName) << std::endl;
    std::cout << "Location: " << pdfSignature->GetLocation(signatureName) << std::endl;
}
} // namespace Facades::Examples::PDF_FileSignature
```
