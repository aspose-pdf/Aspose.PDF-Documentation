---
title: "编辑 PDF 的 C++ 页面属性"
linktitle: "PdfPageEditor 类"
type: docs
weight: 120
url: /zh/cpp/pdfpageeditor-class/
description: "使用 Aspose.PDF for C++ 更改页面尺寸、旋转、对齐方式、过渡效果、位置以及缩放设置，并检查页面边框。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中更改 PDF 页面几何结构与呈现方式"
Abstract: "使用 PdfPageEditor 配置页面尺寸、旋转、缩放及呈现设置。本示例还读取了页面边框并生成页面属性报告。"
---

使用 [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) 更改页面尺寸、旋转角度、对齐方式、过渡效果、位置及缩放级别，并检查页面边框。

ProcessPages 将所做编辑限制为指定页面；每页旋转示例要求至少包含三页；演示文稿过渡效果取决于查看器对输出内容的呈现方式。

这些代码片段是独立的示例函数，包含其 SDK 和示例命名空间。配置 Aspose.PDF for C++ SDK，提供示例所引用的输入资源，并选择可写输出路径。示例保留源字段名称、页面索引、坐标和选项。

## PdfPageEditor 工作流

- [更改 PDF 页面尺寸](#change-pdf-page-size)
- [编辑 PDF 页面](#edit-pdf-pages)
- [获取 PDF 页面属性](#get-pdf-page-properties)
- [设置单个页面的旋转角度](#set-individual-page-rotations)
- [旋转所选页面](#rotate-selected-pages)
- [设置 PDF 页面属性](#set-pdf-page-properties)

## 更改 PDF 页面尺寸 {#change-pdf-page-size}

选择第 1 页，并将其尺寸更改为 Letter（信纸）.

1. 创建 [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用示例值，通过 [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) 设置处理页面。
1. 通过 [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) 设置页面尺寸，使用示例值。
1. 使用 [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)::`Save()` 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfPageEditor.h>
#include <Aspose.PDF.Cpp/PageSize.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_PageEditor
{
	using namespace System;
	using namespace Aspose::Pdf;
	using Aspose::Pdf::Facades::PdfPageEditor;

	void ChangePdfPageSize(String inputFile, String outputFile)
	{
		auto editor = MakeObject<PdfPageEditor>();
		editor->BindPdf(inputFile);

		editor->set_ProcessPages(MakeArray<int>({ 1 }));
		editor->set_PageSize(PageSize::get_PageLetter());

		editor->Save(outputFile);
	}
} // namespace Facades::Examples::PDF_PageEditor
```

## 编辑 PDF 页面 {#edit-pdf-pages}

配置页面 1，使用账簿尺寸、右对齐、90 度旋转、缩放比例 1，以及演示计时设置。

1. 创建 [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用示例值，通过 [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) 设置处理页面。
1. 通过 [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) 设置水平对齐方式，使用示例值。
1. 通过 [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) 设置切换类型，使用示例值。
1. 通过 [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) 设置切换持续时间，使用示例值。
1. 通过 [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) 设置显示持续时间，使用示例值。
1. 通过 [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) 设置页面尺寸，使用示例值。
1. 通过 [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) 设置旋转（使用示例值）。
1. 通过 [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) 设置缩放（使用示例值）。
1. 使用 [PdfPageEditor::GetPageRotation()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/getpagerotation/) 读取页面旋转角度。
1. 使用 [PdfPageEditor::GetPages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/getpages/) 读取页数。
1. 使用 [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)::`Save()` 保存生成的 PDF。
1. 打印示例中显示的结果或诊断信息。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfPageEditor.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/PageSize.h>
#include <iostream>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_PageEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfPageEditor;

void EditPdfPages(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfPageEditor>();
    editor->BindPdf(inputFile);

    editor->set_ProcessPages(MakeArray<int>({1}));
    editor->set_HorizontalAlignment(HorizontalAlignment::Right);
    editor->set_TransitionType(2);
    editor->set_TransitionDuration(5);
    editor->set_DisplayDuration(5);
    editor->set_PageSize(PageSize::get_PageLedger());
    editor->set_Rotation(90);
    editor->set_Zoom(1.0f);
    std::cout << editor->GetPageRotation(1) << std::endl;
    std::cout << editor->GetPages() << std::endl;

    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_PageEditor
```

## 获取 PDF 页面属性 {#get-pdf-page-properties}

将第 1 页的旋转角度、总页数以及裁剪框、艺术框、出血框、版面框和媒体框写入文本报告。

1. 创建 [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [PdfPageEditor::GetPageRotation()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/getpagerotation/) 读取页面旋转角度。
1. 使用 [PdfPageEditor::GetPages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/getpages/) 读取页数。
1. 使用 [PdfPageEditor::GetPageBoxSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/getpageboxsize/) 读取页面框信息。
1. 将收集到的值写入输出文本文件。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfPageEditor.h>
#include <drawing/rectangle.h>
#include <iostream>
#include <string>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_PageEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfPageEditor;

void GetPdfPageProperties(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfPageEditor>();
    editor->BindPdf(inputFile);
    String report =
        String::Format(u"Page 1 Rotation: {0}\nTotal Pages: {1}\n", editor->GetPageRotation(1), editor->GetPages());
    for (const auto &box : {u"trim", u"art", u"bleed", u"crop", u"media"})
        report += String(box) + u": " + editor->GetPageBoxSize(1, box).ToString() + u"\n";
    std::cout << report << std::endl;
    System::IO::File::WriteAllText(outputFile, report);
}
} // namespace Facades::Examples::PDF_PageEditor
```

## 设置单个页面的旋转角度 {#set-individual-page-rotations}

将页面 1、2 和 3 的旋转角度分别设为 90 度、180 度和 270 度。

1. 创建 [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 通过 [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) 设置页面旋转，使用示例值。
1. 使用 [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)::`Save()` 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfPageEditor.h>
#include <system/collections/dictionary.h>
#include <system/string.h>

namespace Facades::Examples::PDF_PageEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfPageEditor;

void RotatePages1(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfPageEditor>();
    editor->BindPdf(inputFile);

    auto rotations = MakeObject<System::Collections::Generic::Dictionary<int, int>>();
    rotations->Add(1, 90);
    rotations->Add(2, 180);
    rotations->Add(3, 270);
    editor->set_PageRotations(rotations);

    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_PageEditor
```

## 旋转所选页面 {#rotate-selected-pages}

将页面 1 和 3 旋转 90 度。

1. 创建 [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用示例值，通过 [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) 设置处理页面。
1. 通过 [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) 设置旋转（使用示例值）。
1. 使用 [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)::`Save()` 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfPageEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_PageEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfPageEditor;

void RotatePages2(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfPageEditor>();
    editor->BindPdf(inputFile);

    editor->set_ProcessPages(MakeArray<int>({1, 3}));
    editor->set_Rotation(90);

    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_PageEditor
```

## 设置 PDF 页面属性 {#set-pdf-page-properties}

将页面内容移动(100, 100)并设置缩放比例为 2。

1. 创建 [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 通过 [PdfPageEditor::MovePosition()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/moveposition/) 移动页面内容。
1. 通过 [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) 设置缩放（使用示例值）。
1. 使用 [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)::`Save()` 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfPageEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_PageEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfPageEditor;

void SetPdfPageProperties(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfPageEditor>();
    editor->BindPdf(inputFile);

    editor->MovePosition(100, 100);
    editor->set_Zoom(2.0f);

    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_PageEditor
```
