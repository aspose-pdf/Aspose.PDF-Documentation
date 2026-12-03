---
title: 在 C++ 中导出为 XML
linktitle: 导出为 XML
type: docs
weight: 40
url: /zh/cpp/export-to-xml/
description: 在 C++ 中使用 Aspose.PDF 的 Form Facade 导出为 XML。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 Form Facade 导出为 XML
Abstract: 将绑定的表单数据导出到 XML 输出流。
---

使用 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 完成此任务。下面的示例保留原始的 C++ 代码和 API 参考步骤。

## 导出 XML

将绑定的表单数据导出到 XML 输出流。

1. 创建 [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)。
1. 使用 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) 绑定 PDF 输入。
1. 使用 [Form::ExportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/exportxml/) 写入 XML 数据。
1. 使用输出流作为导出的数据文件。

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

void ExportXml(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    auto outputStream = System::IO::File::Create(outputFile);

    form->Facade::BindPdf(inputFile);
    form->ExportXml(outputStream);
}
} // namespace Facades::Examples::PDF_Form
```
