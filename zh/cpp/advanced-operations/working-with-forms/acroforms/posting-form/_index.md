---
title: 在 C++ 中添加 PDF 表单提交操作
linktitle: 发布表单
type: docs
weight: 60
url: /zh/cpp/posting-acroform-data/
description: 使用 Aspose.PDF for C++ 在 PDF 中添加提交按钮或配置显式的 SubmitFormAction。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中配置 PDF 提交按钮和提交目标
Abstract: 学习如何使用 Aspose.PDF for C++ 添加表单提交控件。一个示例使用 FormEditor，另一个将 SubmitFormAction 附加到按钮字段。
aliases:
    - "/zh/cpp/posting-form/"
---

使用 Aspose.PDF for C++ 在 PDF 中添加提交按钮或配置显式的 SubmitFormAction。

## 使用 FormEditor 添加提交按钮

localhost URL 是一个示例提交目标。创建 PDF 并不会发送表单；提交取决于在支持的 PDF 查看器中的激活以及可用的端点。

1. 使用输入和输出路径创建 [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)。
1. 调用 [AddSubmitBtn()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)，并提供按钮名称、第 1 页、标题、目标 URL 和矩形区域。
1. 保存已编辑的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>

using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::FormEditor;
void AddSubmitButton(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>(inputFile, outputFile);
    editor->AddSubmitBtn(String(u"submitbutton"), 1, String(u"Submit"),
        String(u"http://localhost/testing/show"), 100, 450, 150, 475);
    editor->Save();
}
```

## 将提交操作附加到按钮上

示例保留 http://localhost:3000/submit 作为本地示例端点。请根据接收应用进行调整；该代码片段不会启动服务器或执行提交。

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 创建一个 [SubmitFormAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/submitformaction/) 并通过 [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) 设置其 URL。
1. 设置 ExportFormat 和 SubmitCoordinates 标志。
1. 在第 1 页创建一个 [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/)，设置其名称和标题，并分配 OnActivated。
1. 将按钮添加到第 1 页的 [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。

```cpp
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/RadioButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/SubmitFormAction.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>

#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Forms;


void AddSubmitAction(String inputFile, String outputFile)
{

    auto document = MakeObject<Document>(inputFile);
    auto submitAction = MakeObject<SubmitFormAction>();
    submitAction->set_Url(MakeObject<FileSpecification>(String(u"http://localhost:3000/submit")));
    submitAction->set_Flags(SubmitFormAction::ExportFormat | SubmitFormAction::SubmitCoordinates);

    auto submitButton = MakeObject<ButtonField>(
        document->get_Pages()->idx_get(1),
        MakeObject<Aspose::Pdf::Rectangle>(10, 10, 100, 40));
    submitButton->set_PartialName(String(u"SubmitButton"));
    submitButton->set_Value(String(u"Submit"));
    submitButton->set_OnActivated(submitAction);

    document->get_Form()->Add(submitButton, 1);
    document->Save(outputFile);
}
```
