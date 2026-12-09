---
title: "从印章中提取图像（C++）"
linktitle: "从印章中提取图像"
type: docs
weight: 10
url: /zh/cpp/extract-image-from-stamp/
description: "使用 PdfContentEditor 适配器在 Aspose.PDF 中从印章中提取图像（C++）"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 PdfContentEditor 适配器从印章中提取图像"
Abstract: "读取第 1 页的印章并保存第一个印章图像为 PNG。如果未找到印章则抛出错误。"
---

为此任务使用 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)。以下示例保留原始 C++ 代码和 API 参考步骤。

## 从印章中提取图像

读取第 1 页的印章并保存第一个印章图像为 PNG。如果未找到印章则抛出错误。

1. 创建 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [PdfContentEditor::GetStamps()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/getstamps/) 读取页面印章信息。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <Aspose.PDF.Cpp/Facades/StampInfo.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <drawing/image.h>
#include <drawing/imaging/image_format.h>
#include <stdexcept>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractImageFromStamp(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();
    editor->BindPdf(inputFile);
    auto infos = editor->GetStamps(1);
    if (infos->get_Length() == 0)
        throw std::runtime_error("No stamps found");
    infos->idx_get(0)->get_Image()->Save(outputFile, System::Drawing::Imaging::ImageFormat::get_Png());
}
} // namespace Facades::Examples::PDF_ContentEditor
```
