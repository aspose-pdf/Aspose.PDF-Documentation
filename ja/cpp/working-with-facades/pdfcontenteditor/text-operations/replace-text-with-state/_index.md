---
title: "C++ におけるテキストの状態への置換"
linktitle: "テキストの状態への置換"
type: docs
weight: 50
url: /ja/cpp/replace-text-with-state/
description: "Aspose.PDF 内の PdfContentEditor ファサードを使用した C++ におけるテキストの状態への置換。"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfContentEditor ファサードを使用したテキストの状態への置換"
Abstract: "ソフトウェアを SOFTWARE に、青色、14ポイント文字、ReplaceAll スコープを使用して置換。"
---

本タスクには[PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)を使用してください。以下の例では、元のC++コードとAPIリファレンスの手順をそのまま残しています。

## テキストを状態に置き換えます

ソフトウェアを青色、14ポイントのフォントで「SOFTWARE」に置き換え、すべて置換のスコープを適用します。

1. [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/)を通じてテキストの外観を設定してください。
1. [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)を作成してください。
1. PDFの入力を[Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)にバインドします。
1. 置換対象のテキストを [PdfContentEditor::ReplaceText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/replacetext/) で置換してください。
1. 結果の PDF を [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()` として保存してください。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <Aspose.PDF.Cpp/Facades/ReplaceTextStrategy.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using namespace Aspose::Pdf::Text;
using PdfColor = Aspose::Pdf::Color;

void ReplaceTextWithState(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    auto textState = MakeObject<TextState>();
    textState->set_ForegroundColor(PdfColor::get_Blue());
    textState->set_FontSize(14);
    editor->get_ReplaceTextStrategy()->set_ReplaceScope(ReplaceTextStrategy::Scope::ReplaceAll);
    editor->ReplaceText(u"software", u"SOFTWARE", textState);
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
