---
title: "C++ における PDF アノテーションの管理"
linktitle: "PdfAnnotationEditor クラス"
type: docs
weight: 40
url: /ja/cpp/pdfannotationeditor-class/
description: "Aspose.PDF for C++ を使用してアノテーションの削除、抽出、平坦化、修正、および移転、または XFDF を介したアノテーションデータの交換を行います。"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++ における PDF アノテーションデータの編集および交換"
Abstract: "PdfAnnotationEditor を使用してアノテーションのフィルタリング、修正、削除、または他への移転、または PDF への移転を行います。サンプルには、XFDF の往復処理、テキスト抽出、著者名の置換、平坦化設定が含まれます。"
---

[PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/) を使用して注釈の削除、抽出、平坦化、変更、および転送を行い、XFDF を通じて注釈データの交換を行います。

注釈インポートの例では、注釈のインポート前に空の宛先ページを作成します。元のページのコンテンツはコピーされません。また、平坦化の例では ApplyRedactions を有効にします。

スニペットは、各自の SDK インクルードおよび例の名前空間を備えた独立したサンプル関数です。Aspose.PDF for C++ SDK を設定し、サンプルで参照される入力リソースを用意し、書き込み可能な出力パスを選択してください。例では、元のフィールド名、ページインデックス、座標、およびオプションをそのまま保持します。

## PdfAnnotationEditor ワークフロー

- [タイプ別にすべての注釈を削除](#delete-all-annotations-by-type)
- [すべての注釈を削除](#delete-all-annotations)
- [名前で注釈を削除](#delete-annotation-by-name)
- [注釈の抽出](#extract-annotations)
- [注釈を平坦化します。](#flatten-annotations)
- [注釈をインポートします。](#import-annotations)
- [すべてのアノテーションをインポート／エクスポート XFDF](#import-export-all-annotations-xfdf)
- [選択したアノテーションをインポート／エクスポート XFDF  ZXERAB0018XZ 注釈の著者を変更する](#import-export-selected-annotations-xfdf)
- [注釈の著者を変更](#modify-annotations-author)
- [注釈の修正](#modify-annotations)

## タイプ別にすべての注釈を削除 {#delete-all-annotations-by-type}

結合済み PDF からテキスト注釈とフリーテキスト注釈を削除する。

1. [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)を作成してください。
1. PDFの入力を[Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)にバインドします。
1. [PdfAnnotationEditor::DeleteAnnotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/deleteannotations/) を使用して、選択された注釈を削除してください。
1. [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()` を使用して、結果の PDF を保存してください。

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

## すべての注釈を削除 {#delete-all-annotations}

結び付けられた PDF からすべての注釈を削除します。

1. [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)を作成してください。
1. PDFの入力を[Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)にバインドします。
1. [PdfAnnotationEditor::DeleteAnnotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/deleteannotations/) を使用して、選択された注釈を削除してください。
1. [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()` を使用して、結果の PDF を保存してください。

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

## 名前で注釈を削除 {#delete-annotation-by-name}

sample-note-1 という名前の注釈を削除します。

1. [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)を作成してください。
1. PDFの入力を[Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)にバインドします。
1. 、[PdfAnnotationEditor::DeleteAnnotation()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/deleteannotation/)で指定されたアノテーションを削除してください。
1. [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()` を使用して、結果の PDF を保存してください。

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

## 注釈の抽出 {#extract-annotations}

すべてのページからテキストおよびフリーテキスト注釈の内容を抽出し、テキストファイルに書き込む。

1. [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)を作成してください。
1. PDFの入力を[Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)にバインドします。
1. [PdfAnnotationEditor::ExtractAnnotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/extractannotations/) を使用して、選択された注釈タイプおよびページ範囲を抽出してください。
1. 収集した値を出力テキストファイルに書き込んでください。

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

## 注釈を平坦化します {#flatten-annotations}

画面隠蔽が有効、イベントが無効、ボタンが非表示、外観が更新された状態で注釈を平坦化します。

1. [Form::FlattenSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/flattensettings/) を画面隠蔽、イベント、ボタン、外観の処理用に設定してください。
1. [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)を作成してください。
1. PDFの入力を[Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)にバインドします。
1. 平面化設定を [PdfAnnotationEditor::FlatteningAnnotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/flatteningannotations/) に適用してください。
1. [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()` を使用して、結果の PDF を保存してください。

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

## 注釈のインポート {#import-annotations}

ソースと同じページ数の空白の宛先を作成し、その注釈をインポートします。

1. [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)を作成してください。
1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成または開き、表示されている通りにそのページを準備します。
1. PDFの入力を[Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)にバインドします。
1. [PdfAnnotationEditor::ImportAnnotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/importannotations/) を使用して注釈をターゲット PDF にインポートしてください。
1. [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()` を使用して、結果の PDF を保存してください。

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

## すべての注釈をインポート／エクスポートする XFDF {#import-export-all-annotations-xfdf}

注釈を outputFile.xfdf にエクスポートし、その後、ページ数が一致する空白のドキュメントにそのファイルをインポートします。

1. [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)を作成してください。
1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成または開き、表示されている通りにそのページを準備します。
1. PDFの入力を[Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)にバインドします。
1. [PdfAnnotationEditor::ExportAnnotationsToXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/exportannotationstoxfdf/) を使用してすべての注釈をエクスポートしてください。
1. XFDF の注釈を [PdfAnnotationEditor::ImportAnnotationsFromXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/importannotationsfromxfdf/) でインポートしてください。
1. [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()` を使用して、結果の PDF を保存してください。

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

## 選択した注釈をインポート／エクスポート XFDF {#import-export-selected-annotations-xfdf}

ソースページ範囲内にあるテキスト注釈およびフリーテキスト注釈のみをエクスポートし、XFDFを空白のターゲットページにインポートします。

1. [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)を作成してください。
1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成または開き、表示されている通りにそのページを準備します。
1. PDFの入力を[Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)にバインドします。
1. 選択した注釈タイプを[PdfAnnotationEditor::ExportAnnotationsXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/exportannotationsxfdf/)でエクスポートしてください。
1. XFDF の注釈を [PdfAnnotationEditor::ImportAnnotationsFromXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/importannotationsfromxfdf/) でインポートしてください。
1. [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()` を使用して、結果の PDF を保存してください。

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

## 注釈の著者を変更 {#modify-annotations-author}

文書ページ範囲全体で著者「Aspose User」を Aspose.PDF ユーザーに置換します。

1. [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)を作成してください。
1. PDFの入力を[Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)にバインドします。
1. 一致する注釈の作成者を [PdfAnnotationEditor::ModifyAnnotationsAuthor()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/modifyannotationsauthor/) に置換してください。
1. [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()` を使用して、結果の PDF を保存してください。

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

## 注釈の修正 {#modify-annotations}

テキスト注釈テンプレートを使用して、1ページ目の注釈のタイトル、件名、および内容を更新します。

1. [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)を作成してください。
1. PDFの入力を[Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)にバインドします。
1. [PdfAnnotationEditor::ModifyAnnotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/modifyannotations/)を使用して注釈テンプレートを適用してください。
1. [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()` を使用して、結果の PDF を保存してください。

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
