---
title: C++での外部フィールドのコピー
linktitle: 外部フィールドのコピー
type: docs
weight: 30
url: /ja/cpp/copy-outer-field/
description: FormEditorファサードを使用したC++での外部フィールドのコピー（Aspose.PDF）。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: FormEditorファサードを使用した外部フィールドのコピー
Abstract: 新しい1ページの宛先PDFを作成し、ソースPDFから「First Name」をコピーします。
---

このタスクには[FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)を使用します。以下の例では、元のC++コードおよびAPIリファレンスの手順を保持しています。

## 外部フィールドのコピー

新しい1ページの宛先PDFを作成し、ソースPDFから「First Name」をコピーします。

1. [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/). を作成してください。
1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成または開き、ページを下図のように準備します。
1. PDF 入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/). にバインドする
1. PDF から [FormEditor::CopyOuterField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/copyouterfield/). を使用してフィールドをコピーしてください。
1. PDF を [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CopyOuterField(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();

    document->get_Pages()->Add();
    document->Save(outputFile);

    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(outputFile);
    editor->CopyOuterField(inputFile, u"First Name", 1, 200, 600);
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
