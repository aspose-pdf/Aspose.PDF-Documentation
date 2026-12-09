---
title: "许可证与评估"
linktitle: "许可证和限制"
type: docs
weight: 50
url: /zh/cpp/licensing/
description: "评估 Aspose.PDF for C++，了解评估限制，并从文件或流中应用许可证。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "将许可证应用于 Aspose.PDF for C++"
Abstract: "在处理文档前，可使用有文档说明的试用限制评估库，或应用许可证。示例展示了如何从显式文件路径或可读流中加载许可证。"
---

Aspose.PDF for C++ 可在购买前进行评估。评估文档描述了带水印的输出以及每组最多处理四项的限制。

当您需要在不受这些限制的情况下进行评估时，请请求 [临时许可证](https://purchase.aspose.com/temporary-license/)。有关商业授权，请参阅 [定价与购买选项](https://purchase.aspose.com/pricing/pdf/cpp/)。

## 从文件应用许可证

1. 创建一个 [License](https://reference.aspose.com/pdf/cpp/aspose.pdf/license/) 对象。
1. 在处理 PDF 之前，使用许可证路径调用 [SetLicense()](https://reference.aspose.com/pdf/cpp/aspose.pdf/license/setlicense/)。

```cpp
#include <Aspose.PDF.Cpp/License.h>
#include <system/string.h>

void ApplyLicense(System::String licenseFile)
{
    auto license = System::MakeObject<Aspose::Pdf::License>();
    license->SetLicense(licenseFile);
}
```

## 从流中应用许可证

将许可证文件作为可读流打开，并将其传递给 SetLicense()。

```cpp
#include <Aspose.PDF.Cpp/License.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

void ApplyLicenseFromStream(System::String licenseFile)
{
    auto stream = System::IO::File::OpenRead(licenseFile);
    auto license = System::MakeObject<Aspose::Pdf::License>();
    license->SetLicense(stream);
    stream->Close();
}
```

使用显式路径以避免依赖工作目录查找。购买或临时许可证均使用相同的初始化方式。
