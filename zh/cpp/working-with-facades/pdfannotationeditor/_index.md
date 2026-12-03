---
title: 在 C++ 中管理 PDF 注释
linktitle: PdfAnnotationEditor 类
type: docs
weight: 40
url: /zh/cpp/pdfannotationeditor-class/
description: 删除、提取、扁平化、修改和转移注释，并通过 XFDF 使用 Aspose.PDF for C++ 交换注释数据。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中编辑和交换 PDF 注释数据
Abstract: 使用 PdfAnnotationEditor 来筛选、修改和删除批注，或将其转移到另一个 PDF。示例包括 XFDF 往返、文本提取、作者替换和扁平化设置。
aliases:
    - "/zh/cpp/add-delete-and-get-annotation-facades/"
    - "/zh/cpp/import-export-xfdf/"
    - "/zh/cpp/working-with-annotations-facades/"
---

使用 [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/) 删除、提取、扁平化、修改和传输注释，并通过 XFDF 交换注释数据。

注释导入示例在导入注释之前会创建空白目标页；它们不会复制原始页面内容。扁平化示例启用了 ApplyRedactions。

这些代码片段是独立的示例函数，包含各自的 SDK 引用和示例命名空间。配置 Aspose.PDF for C++ SDK，提供示例引用的输入资源，并选择可写的输出路径。示例保留源字段名称、页面索引、坐标和选项。

## PdfAnnotationEditor 工作流

- [按类型删除所有注释 ](#delete-all-annotations-by-type)
- [删除所有注释 ](#delete-all-annotations)
- [按名称删除注释 ](#delete-annotation-by-name)
- [提取批注 ](#extract-annotations)
- [扁平化注释 ](#flatten-annotations)
- [导入注释 ](#import-annotations)
- [导入导出所有注释 XFDF](#import-export-all-annotations-xfdf)
- [导入导出选定的注释 XFDF](#import-export-selected-annotations-xfdf)
- [修改批注作者 ](#modify-annotations-author)
- [修改批注 ](#modify-annotations)

<a id="delete-all-annotations-by-type"></a>

## 按类型删除所有注释

删除已绑定 PDF 中的 Text 和 FreeText 注释。

1. 创建 [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)。
1. 将 PDF 输入绑定至 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [PdfAnnotationEditor::DeleteAnnotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/deleteannotations/) 删除所选注释。
1. 使用 [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()`. 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfAnnotationEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_AnnotationEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfAnnotationEditor;

void DeleteAllAnnotationsByType(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfAnnotationEditor>();
    editor->BindPdf(inputFile);

    editor->DeleteAnnotations(u"Text");
    editor->DeleteAnnotations(u"FreeText");

    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_AnnotationEditor
```

<a id="delete-all-annotations"></a>

## 删除所有注释

删除绑定的 PDF 中的所有批注。

1. 创建 [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)。
1. 将 PDF 输入与 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) 绑定。
1. 使用 [PdfAnnotationEditor::DeleteAnnotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/deleteannotations/) 删除选定的批注。
1. 使用 [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()`. 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfAnnotationEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_AnnotationEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void DeleteAllAnnotations(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfAnnotationEditor>();
    editor->BindPdf(inputFile);
    editor->DeleteAnnotations();
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_AnnotationEditor
```

<a id="delete-annotation-by-name"></a>

## 按名称删除注释

删除名为 sample-note-1 的注释。

1. 创建 [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [PdfAnnotationEditor::DeleteAnnotation()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/deleteannotation/) 删除已命名的注释。
1. 将生成的 PDF 保存为 [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()`。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfAnnotationEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_AnnotationEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfAnnotationEditor;

void DeleteAnnotationByName(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfAnnotationEditor>();
    editor->BindPdf(inputFile);
    editor->DeleteAnnotation(u"sample-note-1");
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_AnnotationEditor
```

<a id="extract-annotations"></a>

## 提取注释

提取所有页面的文本和自由文本注释内容，并将其写入文本文件。

1. 创建 [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)。
1. 使用 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) 绑定 PDF 输入。
1. 使用 [PdfAnnotationEditor::ExtractAnnotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/extractannotations/) 提取所选注释类型和页面范围。
1. 将收集的值写入输出文本文件。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfAnnotationEditor.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/array.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_AnnotationEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfAnnotationEditor;

void ExtractAnnotations(String inputFile, String outputFile)
{
    auto types = MakeArray<Annotations::AnnotationType>(
        {Annotations::AnnotationType::FreeText, Annotations::AnnotationType::Text});

    auto editor = MakeObject<PdfAnnotationEditor>();
    editor->BindPdf(inputFile);
    String contents;
    for (auto annotation : editor->ExtractAnnotations(1, editor->get_Document()->get_Pages()->get_Count(), types))
        contents += annotation->get_Contents() + u"\n";
    System::IO::File::WriteAllText(outputFile, contents);
}
} // namespace Facades::Examples::PDF_AnnotationEditor
```

<a id="flatten-annotations"></a>

## 扁平化注释

在启用脱敏应用、禁用事件、隐藏按钮并更新外观的情况下，展平注释。

1. 配置 [Form::FlattenSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/flattensettings/) 用于遮蔽、事件、按钮和外观处理。
1. 创建 [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)。
1. 使用 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) 绑定 PDF 输入。
1. 使用 [PdfAnnotationEditor::FlatteningAnnotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/flatteningannotations/) 应用扁平化设置。
1. 使用 [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()`. 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfAnnotationEditor.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <system/string.h>

namespace Facades::Examples::PDF_AnnotationEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfAnnotationEditor;

void FlattenAnnotations(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfAnnotationEditor>();
    editor->BindPdf(inputFile);

    auto settings = MakeObject<Forms::Form::FlattenSettings>();
    settings->set_ApplyRedactions(true);
    settings->set_CallEvents(false);
    settings->set_HideButtons(true);
    settings->set_UpdateAppearances(true);
    editor->FlatteningAnnotations(settings);

    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_AnnotationEditor
```

<a id="import-annotations"></a>

## 导入批注

创建一个具有与源相同页数的空白目标，并导入其注释。

1. 创建 [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)。
1. 创建或打开 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并按所示准备其页面。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [PdfAnnotationEditor::ImportAnnotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/importannotations/) 将注释导入目标 PDF。
1. 使用 [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()`. 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfAnnotationEditor.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_AnnotationEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfAnnotationEditor;

void ImportAnnotations(String inputFile, String outputFile)
{
    auto source = MakeObject<Document>(inputFile);
    auto target = MakeObject<Document>();
    for (int i = 0; i < source->get_Pages()->get_Count(); ++i)
        target->get_Pages()->Add();
    auto editor = MakeObject<PdfAnnotationEditor>();
    editor->BindPdf(target);
    editor->ImportAnnotations(MakeArray<String>({inputFile}));
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_AnnotationEditor
```

<a id="import-export-all-annotations-xfdf"></a>

## 导入导出所有批注 XFDF

将注释导出到 outputFile.xfdf，然后将该文件导入具有匹配页数的空白文档中。

1. 创建 [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)。
1. 创建或打开 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并按示例准备其页面。
1. 将 PDF 输入与 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) 绑定。
1. 导出所有批注使用 [PdfAnnotationEditor::ExportAnnotationsToXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/exportannotationstoxfdf/)。
1. 使用 [PdfAnnotationEditor::ImportAnnotationsFromXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/importannotationsfromxfdf/) 导入 XFDF 注释。
1. 使用 [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()`. 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfAnnotationEditor.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_AnnotationEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfAnnotationEditor;

void ImportExportAllAnnotationsXfdf(String inputFile, String outputFile)
{
    String xfdfFile = outputFile + u".xfdf";
    auto editor = MakeObject<PdfAnnotationEditor>();
    editor->BindPdf(inputFile);
    int count = editor->get_Document()->get_Pages()->get_Count();
    auto stream = System::IO::File::Create(xfdfFile);
    editor->ExportAnnotationsToXfdf(stream);
    stream->Close();
    auto target = MakeObject<Document>();
    for (int page = 0; page < count; ++page)
    {
        target->get_Pages()->Add();
    }
    auto importer = MakeObject<PdfAnnotationEditor>();
    importer->BindPdf(target);
    importer->ImportAnnotationsFromXfdf(xfdfFile);
    importer->Save(outputFile);
}
} // namespace Facades::Examples::PDF_AnnotationEditor
```

<a id="import-export-selected-annotations-xfdf"></a>

## 导入导出选定的注释 XFDF

仅导出源页范围内的 Text 和 FreeText 注释，然后将 XFDF 导入空白目标页。

1. 创建 [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)。
1. 创建或打开 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并按示例准备其页面。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [PdfAnnotationEditor::ExportAnnotationsXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/exportannotationsxfdf/) 导出所选的注释类型。
1. 导入 XFDF 注释使用 [PdfAnnotationEditor::ImportAnnotationsFromXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/importannotationsfromxfdf/)。
1. 使用 [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()`. 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfAnnotationEditor.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/array.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_AnnotationEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfAnnotationEditor;

void ImportExportSelectedAnnotationsXfdf(String inputFile, String outputFile)
{
    String xfdfFile = outputFile + u".xfdf";
    auto editor = MakeObject<PdfAnnotationEditor>();
    editor->BindPdf(inputFile);
    int count = editor->get_Document()->get_Pages()->get_Count();
    auto stream = System::IO::File::Create(xfdfFile);
    auto types = MakeArray<Annotations::AnnotationType>(
        {Annotations::AnnotationType::FreeText, Annotations::AnnotationType::Text});
    editor->ExportAnnotationsXfdf(stream, 1, count, types);
    stream->Close();
    auto target = MakeObject<Document>();
    for (int page = 0; page < count; ++page)
    {
        target->get_Pages()->Add();
    }
    auto importer = MakeObject<PdfAnnotationEditor>();
    importer->BindPdf(target);
    importer->ImportAnnotationsFromXfdf(xfdfFile);
    importer->Save(outputFile);
}
} // namespace Facades::Examples::PDF_AnnotationEditor
```

<a id="modify-annotations-author"></a>

## 修改批注作者

在文档页范围内，将作者 Aspose User 替换为 Aspose.PDF 用户。

1. 创建 [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 将匹配的批注作者替换为 [PdfAnnotationEditor::ModifyAnnotationsAuthor()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/modifyannotationsauthor/)。
1. 将生成的 PDF 保存为 [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()`。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfAnnotationEditor.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/string.h>

namespace Facades::Examples::PDF_AnnotationEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfAnnotationEditor;

void ModifyAnnotationsAuthor(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfAnnotationEditor>();
    editor->BindPdf(inputFile);

    editor->ModifyAnnotationsAuthor(1, editor->get_Document()->get_Pages()->get_Count(), u"Aspose User",
                                    u"Aspose.PDF user");

    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_AnnotationEditor
```

<a id="modify-annotations"></a>

## 修改注释

使用 TextAnnotation 模板更新第 1 页的注释标题、主题和内容。

1. 创建 [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)。
1. 将 PDF 输入绑定至 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [PdfAnnotationEditor::ModifyAnnotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/modifyannotations/) 来应用注释模板。
1. 使用 [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()`. 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfAnnotationEditor.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/TextAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <system/string.h>

namespace Facades::Examples::PDF_AnnotationEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfAnnotationEditor;

void ModifyAnnotations(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfAnnotationEditor>();
    editor->BindPdf(inputFile);

    auto annotation = MakeObject<Annotations::TextAnnotation>(editor->get_Document()->get_Pages()->idx_get(1),
                                                              MakeObject<Rectangle>(200, 400, 400, 600));
    annotation->set_Title(u"Updated title");
    annotation->set_Subject(u"Updated subject");
    annotation->set_Contents(u"Updated sample contents for the annotation");
    editor->ModifyAnnotations(1, 1, annotation);

    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_AnnotationEditor
```
