---
title: C++でテキストボックスフィールドを作成する
linktitle: テキストボックスフィールドを作成する
type: docs
weight: 60
url: /ja/cpp/create-textbox-field/
description: Aspose.PDF の FormEditor ファサードを使用して、C++でテキストボックスフィールドを作成する。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: FormEditor ファサードを使用してテキストボックスフィールドを作成する
Abstract: ページ1に first_name および last_name のテキストフィールドを追加し、初期値をそれぞれ Alexander および Smith に設定する。
---

このタスクには [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) を使用してください。以下の例では、元のC++コードおよびAPIリファレンスの手順をそのまま保持しています。

## テキストボックスフィールドの作成

ページ1に first_name および last_name のテキストフィールドを追加し、初期値をそれぞれ Alexander および Smith に設定する。

1. [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/). を作成してください。
1. PDF 入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/). にバインドする
1. [FormEditor::AddField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/addfield/). を使ってフィールドを作成してください。
1. [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/). を使って生成された PDF を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/FieldType.h>
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void CreateTextBoxField(String inputFile, String outputFile)
	{
		auto editor = MakeObject<FormEditor>();

		editor->BindPdf(inputFile);
		editor->AddField(FieldType::Text, u"first_name", u"Alexander", 1, 50, 570, 150, 590);
		editor->AddField(FieldType::Text, u"last_name", u"Smith", 1, 235, 570, 330, 590);
		editor->SaveableFacade::Save(outputFile);
	}
} // namespace Facades::Examples::PDF_FormEditor
```
