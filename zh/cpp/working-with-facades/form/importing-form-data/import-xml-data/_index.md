---
title: 在 C++ 中导入 XML 数据
linktitle: 导入 XML 数据
type: docs
weight: 40
url: /zh/cpp/import-xml-data/
description: 在 Aspose.PDF 中使用 Form 门面在 C++ 中导入 XML 数据。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 Form 门面导入 XML 数据
Abstract: 从 dataFile 读取 XML 数据并将其导入到绑定的表单中。
---

使用 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 执行此任务。下面的示例保留原始 C++ 代码和 API 参考步骤。

## 导入 XML

从 dataFile 读取 XML 数据并将其导入到绑定的表单中。

1. 创建 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [Form::ImportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/importxml/) 导入 XML 数据。
1. 使用 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)::`Save()`. 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Form
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Form = Aspose::Pdf::Facades::Form;

void ImportXml(String inputFile, String dataFile, String outputFile)
{
    auto form = MakeObject<Form>();
    auto inputStream = System::IO::File::OpenRead(dataFile);

    form->Facade::BindPdf(inputFile);
    form->ImportXml(inputStream);
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
