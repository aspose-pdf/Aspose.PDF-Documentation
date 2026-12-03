---
title: 在 C++ 中解密 PDF 文件
linktitle: 解密 PDF 文件
type: docs
weight: 20
url: /zh/cpp/decrypt-pdf-file/
description: 在 C++ 中使用 Aspose.PDF 中的 PdfFileSecurity facade 解密 PDF 文件。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 PdfFileSecurity Facade 解密 PDF 文件
Abstract: 使用所有者密码解密 PDF 并保存结果。检查 TryDecryptFile，仅在返回 true 时保存；否则打印诊断信息。
---

使用 [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/) 完成此任务。下面的示例保留原始 C++ 代码和 API Reference 步骤。

## 使用所有者密码解密 PDF

使用所有者密码解密 PDF 并保存结果。

1. 创建 [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)。
1. 将 PDF 输入与 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) 绑定。
1. 使用 [PdfFileSecurity::MfDecryptFile()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/mfdecryptfile/) 解密已绑定的 PDF。
1. 使用 [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Save()`. 保存生成的 PDF。
1. 使用 [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Close()`. 关闭外观。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileSecurity.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSecurity
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void DecryptPdfWithOwnerPassword(String inputFile, String outputFile)
{
    auto fileSecurity = MakeObject<PdfFileSecurity>();
    fileSecurity->BindPdf(inputFile);
    fileSecurity->MfDecryptFile(u"owner_password");
    fileSecurity->Save(outputFile);
    fileSecurity->Close();
}
} // namespace Facades::Examples::PDF_FileSecurity
```

## 尝试在不抛出异常的情况下解密 PDF

检查 TryDecryptFile，并仅在返回 true 时保存；否则打印诊断信息。

1. 创建 [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)。
1. 使用 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) 绑定 PDF 输入。
1. 尝试解密并检查 [PdfFileSecurity::TryDecryptFile()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/trydecryptfile/) 的结果。
1. 仅在操作成功后，使用 [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Save()` 保存 PDF。
1. 使用 [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Close()`. 关闭 facade。
1. 打印示例中显示的结果或诊断信息。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileSecurity.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSecurity
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void TryDecryptPdfWithoutException(String inputFile, String outputFile)
{
    auto fileSecurity = MakeObject<PdfFileSecurity>();
    fileSecurity->BindPdf(inputFile);
    if (fileSecurity->TryDecryptFile(u"owner_password"))
    {
        fileSecurity->Save(outputFile);
    }
    else
    {
        std::cout << "Decryption failed. Check password or document security." << std::endl;
    }
    fileSecurity->Close();
}
} // namespace Facades::Examples::PDF_FileSecurity
```
