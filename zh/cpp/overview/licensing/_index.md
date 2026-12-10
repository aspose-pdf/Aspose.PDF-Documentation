---
title: 许可与评估
linktitle: 许可与限制
type: docs
weight: 50
url: /zh/cpp/licensing/
description: 评估 Aspose.PDF for C++，了解评估限制，并从文件或流中应用许可证。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 将许可证应用于 Aspose.PDF for C++
Abstract: 在处理文档之前，使用文档中列出的试用限制评估该库，或先应用许可证。示例展示了如何从明确的文件路径或可读流加载许可证。
---

Aspose.PDF for C++ 可在购买前进行评估。评估文档说明了带水印的输出以及每个集合最多处理四个项目的限制。

当您需要在没有这些限制的情况下进行评估时，请请求 [临时许可证 ](https://purchase.aspose.com/temporary-license/)。有关商业许可，请参阅 [定价和购买选项 ](https://purchase.aspose.com/pricing/pdf/cpp/)。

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

将许可证文件作为可读流打开并传递给 SetLicense()。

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

使用显式路径以避免依赖工作目录查找。对购买的许可证或临时许可证使用相同的初始化。
