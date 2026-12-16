---
title: "C++におけるフィールドの移動"
linktitle: "フィールドの移動"
type: docs
weight: 50
url: /ja/cpp/move-field/
description: "C++におけるAspose.PDF内のFormEditorファサードを用いたフィールドの移動。"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "FormEditorファサードを用いたフィールドの移動"
Abstract: "国を矩形 (200, 600, 280, 620) に移動します。"
---

本タスクには[FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)を使用してください。以下の例では、元のC++コードおよびAPIリファレンスの手順をそのまま保持しています。

## フィールドを移動

「Country」を矩形（200, 600, 280, 620）に移動します。

1. [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)を作成してください。
1. PDFの入力を[Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)にバインドします。
1. フィールドの矩形を[FormEditor::MoveField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/movefield/)で設定してください。
1. 結果の PDF を [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/) として保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void MoveField(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->MoveField(u"Country", 200, 600, 280, 620);
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
