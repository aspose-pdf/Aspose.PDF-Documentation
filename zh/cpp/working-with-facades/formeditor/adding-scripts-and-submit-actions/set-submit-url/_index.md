---
title: 在 C++ 中设置提交 URL
linktitle: 设置提交 URL
type: docs
weight: 40
url: /zh/cpp/set-submit-url/
description: 在 C++ 中使用 Aspose.PDF 的 FormEditor 外观设置提交 URL。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 FormEditor 外观设置提交 URL
Abstract: 将 Script_Demo_Button 配置为将 XFDF 提交到示例 HTTPS 端点。
---

使用 [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) 完成此任务。以下示例保留原始 C++ 代码和 API 参考步骤。

## 设置提交 URL

将 Script_Demo_Button 配置为将 XFDF 提交到示例 HTTPS 端点。

1. 创建 [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [FormEditor::SetSubmitUrl()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/setsubmiturl/) 设置提交端点。
1. 使用 [FormEditor::SetSubmitFlag()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/setsubmitflag/) 设置提交格式。
1. 使用 [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/) 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <Aspose.PDF.Cpp/Facades/SubmitFormFlag.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SetSubmitUrl(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->SetSubmitUrl(u"Script_Demo_Button", u"https://www.example.com/submit");
    editor->SetSubmitFlag(u"Script_Demo_Button", SubmitFormFlag::Xfdf);
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
