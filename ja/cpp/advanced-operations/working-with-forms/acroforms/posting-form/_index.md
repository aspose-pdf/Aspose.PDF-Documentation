---
title: C++ で PDF のフォーム送信アクションを追加する
linktitle: フォームの投稿
type: docs
weight: 60
url: /ja/cpp/posting-form/
description: PDF に送信ボタンを追加するか、Aspose.PDF for C++ を使用して明示的な SubmitFormAction を設定します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ における PDF の送信ボタンと送信先の設定
Abstract: Aspose.PDF for C++ を使用してフォーム送信コントロールを追加する方法を学びます。1 つの例では FormEditor を使用し、もう 1 つの例ではボタンフィールドに SubmitFormAction をアタッチしています。
---

Aspose.PDF for C++ を使用して PDF に送信ボタンを追加するか、明示的な SubmitFormAction を設定します。

## FormEditor を使用した送信ボタンの追加

ローカルホストのURLはサンプルの送信先です。PDF を作成してもフォームは送信されません；送信は、対応する PDF ビューアでの有効化と利用可能なエンドポイントに依存します。

1. 入力パスと出力パスを使用して [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) を作成してください。
1. ボタン名、ページ1、キャプション、ターゲットURL、矩形を指定して [AddSubmitBtn()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) を呼び出してください。
1. 編集した PDF を保存してください。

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

## ボタンに送信アクションの添付

この例では、ローカルなサンプルエンドポイントとして http://localhost:3000/submit をそのまま保持しています。受信側のアプリケーションに合わせて調整してください。このスニペットは、サーバーを起動したり、送信処理を行ったりすることはありません。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. [SubmitFormAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/submitformaction/) を作成し、[FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/). を通じてその URL を設定してください。
1. ExportFormat および SubmitCoordinates フラグを設定してください。
1. ページ 1 上に [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) を作成し、その名前とキャプションを設定した上で OnActivated を割り当てます
1. ボタンをページ 1 の [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) に追加してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して PDF を保存してください。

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
