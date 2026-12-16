---
title: C++での内部フィールドのコピー
linktitle: 内部フィールドのコピー
type: docs
weight: 20
url: /ja/cpp/copy-inner-field/
description: Aspose.PDF の FormEditor ファサードを使用した C++ での内部フィールドのコピー
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: FormEditor ファサードを使用したコピー
Abstract: 2ページ目の指定された座標に「姓」を「姓」にコピー
---

このタスクには [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) を使用してください。以下の例では、元の C++ コードおよび API リファレンスの手順をそのまま保持しています。

## インナー フィールドをコピー

2ページ目の指定された座標に「姓」を「姓」にコピー

1. [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/). を作成してください。
1. PDF 入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/). にバインド
1. [FormEditor::CopyInnerField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/copyinnerfield/). を使用してドキュメント内のフィールドをコピーしてください。
1. [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/). を使用して生成された PDF を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CopyInnerField(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->CopyInnerField(u"First Name", u"First Name Copy", 2, 200, 600);
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
