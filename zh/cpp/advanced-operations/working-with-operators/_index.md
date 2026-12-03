---
title: 在 C++ 中使用 PDF 操作符
linktitle: 操作符的使用
type: docs
weight: 80
url: /zh/cpp/operators/
description: 使用 PDF 操作符添加图像、移除选定的图形指令，并使用 Aspose.PDF for C++ 绘制可复用的 XForm。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中控制 PDF 内容流并复用 XForm
Abstract: 了解如何使用 Aspose.PDF for C++ 操作页面内容流。示例使用图形状态和变换操作符放置图像，移除选定的路径绘制操作符，并通过可复用的 XForm 绘制两次图像。
aliases:
    - "/zh/cpp/working-with-operators/"
---

PDF 操作符是内容流中的指令，用于控制文本、图像和矢量图形的绘制。Aspose.PDF for C++ 对 C++ 的支持通过页面 Contents 集合以及 Aspose::Pdf::Operators 命名空间中的类公开这些指令。

当需要直接控制绘图指令和变换时使用操作符。以下示例修改现有 PDF 的第一页。每个函数接受输入 PDF 路径和输出 PDF 路径。

## 使用 PDF 操作符添加图像

此示例从与输入 PDF 相同的目录加载 PDFOperators.jpg 并将其添加到第一页的资源中。随后追加操作符以绘制该图像。

GSave 用于保存当前图形状态，ConcatenateMatrix 用于缩放并定位图像，Do 用于绘制指定的图像资源，GRestore 用于恢复之前的状态。矩阵指定了一个 100×100 的放置，并在当前坐标系中平移到 (100, 100)。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 将 PDFOperators.jpg 作为文件流打开。
1. 获取首页并将图像添加到其 [Resources.Images](https://reference.aspose.com/pdf/cpp/aspose.pdf/resources/get_images/) 集合中。
1. 追加 [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) 以保留图形状态。
1. 添加 [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/) 以设置图像的缩放和位置。
1. 追加 [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/)，使用返回的图像资源名称。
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

## 删除选定的图形运算符

此示例从首页内容流中收集 Stroke、ClosePathStroke 和 Fill 运算符，并在枚举后删除它们。首先收集运算符可避免在遍历时修改集合。

该示例仅从页面内容流中删除这些运算符类型。它不会删除图像资源、递归编辑 XForm，也不会覆盖所有路径绘制运算符。请将结果与源文档进行比较，因为流中仍然保留其他指令。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 获取首页 [Contents](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_contents/) 集合。
1. 创建一个列表以保存要删除的 [Operator](https://reference.aspose.com/pdf/cpp/aspose.pdf/operator/) 对象。
1. 遍历内容流并收集 [Stroke](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/stroke/),、[ClosePathStroke](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/closepathstroke/), 和 [Fill](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/fill/) 操作符。
1. 调用 [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/delete/) 从 [Contents](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_contents/) 中移除收集的操作符。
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

## 在页面上绘制可重用的 XForm

XForm 是一种表单 XObject，其内容流可以绘制多次。此示例创建一个包含 sample-cover.jpg 的 XForm，并在第一页上绘制两次。

图像文件必须与输入 PDF 位于同一目录。表单内部的矩阵将图像缩放至 200×200 单位。随后页面操作符将表单平移到 (100, 500) 和 (100, 300)，以复用同一表单资源。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF，并使用 sample-cover.jpg 图像流。
1. 获取第一页及其 [Contents](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_contents/) 集合。
1. 在现有页面内容之前插入 [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/)，在其后追加 [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/)，以隔离其图形状态。
1. 追加 [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) 以进行新的绘图操作。
1. 使用 [XForm::CreateNewForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/createnewform/) 创建一个 [XForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/) 并将其注册到页面的 [Resources.Forms](https://reference.aspose.com/pdf/cpp/aspose.pdf/resources/get_forms/) 集合中。
1. 使用 [XImageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/add/) 将图像添加到表单资源中。
1. 将 [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/), [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/), [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/), 和 [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) 添加到表单内容流中。
1. 在每个位置绘制表单，使用单独的 [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/), [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/), [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/), 和 [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) 序列。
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
