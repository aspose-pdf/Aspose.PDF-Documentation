---
title: "在 C++ 中使用 PDF 操作符"
linktitle: "操作符的使用"
type: docs
weight: 80
url: /zh/cpp/operators/
description: "使用 PDF 操作符添加图像、删除选定的图形指令，并使用 Aspose.PDF for C++ 绘制可重用的 XForms。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "控制 PDF 内容流并在 C++ 中重用 XForms"
Abstract: "学习如何使用 Aspose.PDF for C++ 操作符操作页面内容流。示例将带有图形状态和变换操作符的图像放置在页面上，删除选定的路径绘制操作符，并通过可重用的 XForm 两次绘制图像。"
---

PDF 操作符是内容流中的指令，用于控制文本、图像和矢量图形的绘制方式。Aspose.PDF for C++ 通过页面 Contents 集合和 Aspose::Pdf::Operators 命名空间中的类暴露这些指令。

当您需要对绘图指令和变换进行直接控制时，请使用操作符。以下示例修改现有 PDF 的第一页。每个函数接受一个输入 PDF 路径和一个输出 PDF 路径。

## 使用 PDF 操作符添加图像

此示例从与输入 PDF 相同的目录加载 PDFOperators.jpg，并将其添加到第一页资源中。然后追加操作符以绘制该图像。

GSave 保存当前图形状态，ConcatenateMatrix 缩放并定位图像，Do 绘制命名图像资源，GRestore 恢复先前状态。矩阵指定在当前坐标系中 (100, 100) 位置的 100 x 100 放置。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 将 PDFOperators.jpg 打开为文件流。
1. 获取第一页并将图像添加到其 [Resources.Images](https://reference.aspose.com/pdf/cpp/aspose.pdf/resources/get_images/) 集合中。
1. 追加 [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) 以保留图形状态。
1. 添加 [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/) 以设置图像缩放和位置。
1. 附加 [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/)，使用返回的图像资源名称。
1. 添加 [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) 以恢复图形状态。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存输出 PDF 并关闭图像流。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <system/collections/list.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void AddImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto image = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"PDFOperators.jpg"));
    auto page = document->get_Pages()->idx_get(1);
    auto name = page->get_Resources()->get_Images()->Add(image);
    page->get_Contents()->Add(MakeObject<GSave>());
    page->get_Contents()->Add(MakeObject<ConcatenateMatrix>(100, 0, 0, 100, 100, 100));
    page->get_Contents()->Add(MakeObject<Do>(name));
    page->get_Contents()->Add(MakeObject<GRestore>());
    document->Save(outputFile);
    image->Close();
}
```

## 删除选定的图形操作符

本示例从第一页内容流中收集 Stroke、ClosePathStroke 和 Fill 操作符，并在枚举后删除它们。先收集操作符可避免在遍历过程中修改集合。

本示例仅从页面内容流中移除这些操作符类型。它不会移除图像资源、递归编辑 XForms，也不会覆盖所有路径绘制操作符。请对照源文档审查结果，因为流中的其他指令仍保留。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 获取第一页 [Contents](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_contents/) 集合。
1. 创建一个列表，用于存放要移除的 [Operator](https://reference.aspose.com/pdf/cpp/aspose.pdf/operator/) 对象。
1. 遍历内容流并收集 [Stroke](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/stroke/)、[ClosePathStroke](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/closepathstroke/) 和 [Fill](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/fill/) 操作符。
1. 调用 [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/delete/)，以从 [Contents](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_contents/) 中移除已收集的操作符。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存更新后的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <system/collections/list.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void RemoveGraphics(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto contents = document->get_Pages()->idx_get(1)->get_Contents();
    auto removed = MakeObject<System::Collections::Generic::List<SharedPtr<Operator>>>();
    for (auto& item : contents)
    {
        if (System::ExplicitCast<Stroke>(item)
            || System::ExplicitCast<ClosePathStroke>(item)
            || System::ExplicitCast<Fill>(item))
            removed->Add(item);
    }
    contents->Delete(removed);
    document->Save(outputFile);
}
```

## 在页面上绘制可重复使用的 XForm

XForm 是一种形式 XObject，其内容流可以多次绘制。此示例创建一个包含 sample-cover.jpg 的 XForm，并在第一页上绘制两次。

图像文件必须与输入 PDF 在同一目录中。表单内的矩阵将图像缩放为 200x200 单位。随后的页面操作将表单平移到 (100, 500) 和 (100, 300)，复用相同的表单资源。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF，并加载 sample-cover.jpg 图像流。
1. 获取第一页及其 [Contents](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_contents/) 集合。
1. 在现有页面内容之前插入 [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/)，并在其后追加 [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) 以隔离其图形状态。
1. 为新的绘图操作追加 [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/)。
1. 使用 [XForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/) 创建一个 [XForm::CreateNewForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/createnewform/)，并将其注册到页面 [Resources.Forms](https://reference.aspose.com/pdf/cpp/aspose.pdf/resources/get_forms/) 集合中。
1. 使用 [XImageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/add/) 将图像添加到表单资源中。
1. 将 [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/)、[ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/)、[Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) 和 [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) 添加到表单内容流中。
1. 使用单独的 [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/)、[ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/)、[Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) 和 [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) 序列在每个位置绘制表单。
1. 恢复页面图形状态。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存输出 PDF 并关闭图像流。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;


void DrawXForm(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto image = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample-cover.jpg"));
    auto page = document->get_Pages()->idx_get(1);
    auto contents = page->get_Contents();
    contents->Insert(1, MakeObject<GSave>());
    contents->Add(MakeObject<GRestore>());
    contents->Add(MakeObject<GSave>());
    auto form = XForm::CreateNewForm(page, document);
    page->get_Resources()->get_Forms()->Add(form);
    form->get_Contents()->Add(MakeObject<GSave>());
    form->get_Contents()->Add(MakeObject<ConcatenateMatrix>(200, 0, 0, 200, 0, 0));
    auto name = form->get_Resources()->get_Images()->Add(image);
    form->get_Contents()->Add(MakeObject<Do>(name));
    form->get_Contents()->Add(MakeObject<GRestore>());
    for (int y : {500, 300})
    {
        contents->Add(MakeObject<GSave>());
        contents->Add(MakeObject<ConcatenateMatrix>(1, 0, 0, 1, 100, y));
        contents->Add(MakeObject<Do>(form->get_Name()));
        contents->Add(MakeObject<GRestore>());
    }
    contents->Add(MakeObject<GRestore>());
    document->Save(outputFile);
    image->Close();
}
```
