---
title: "C++ で PDF ページのプロパティを編集する"
linktitle: "PdfPageEditor クラス"
type: docs
weight: 120
url: /ja/cpp/pdfpageeditor-class/
description: "Aspose.PDF for C++ を使用してページサイズ、回転、配置、トランジション、位置、およびズームを変更し、ページボックスを検査する。"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++ で PDF のページジオメトリとプレゼンテーションを変更する"
Abstract: "PdfPageEditor を使用してページサイズ、回転、ズーム、およびプレゼンテーション設定を構成します。また、例ではページボックスを読み取り、ページプロパティレポートを生成します。"
---

[PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) を使用して、ページサイズ、回転、配置、トランジション、位置、ズームを変更し、ページボックスを検査します。

ProcessPages は、編集操作を特定のページに限定します。ページごとの回転のサンプルでは、最低3ページが必要です。プレゼンテーション用トランジションは、出力結果を表示するビューアに依存します。

スニペットは、それぞれ独立した SDK のインクルードとサンプル名前空間を持つ、独立したサンプル関数です。Aspose.PDF for C++ SDK を設定し、サンプルで参照される入力リソースを用意し、書き込み可能な出力パスを選択してください。これらの例では、ソースのフィールド名、ページインデックス、座標、およびオプションをそのまま保持します。

## PdfPageEditor のワークフロー

- [PDF のページサイズを変更する](#change-pdf-page-size)
- [PDF のページを編集する](#edit-pdf-pages)
- [PDF のページプロパティを取得する](#get-pdf-page-properties)
- [個々のページの回転を設定する](#set-individual-page-rotations)
- [選択したページを回転する](#rotate-selected-pages)
- [PDF のページプロパティを設定する](#set-pdf-page-properties)

## PDF のページサイズの変更 {#change-pdf-page-size}

ページ1を選択し、そのサイズをレターに変更する。

1. [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) を作成してください。
1. PDFの入力を[Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)でバインドします。
1. 例示値を使用して[PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)で処理ページを設定してください。
1. 例示値を使用して[PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)でページサイズを設定してください。
1. 結果のPDFを[PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)::`Save()`で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfPageEditor.h>
#include <Aspose.PDF.Cpp/PageSize.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_PageEditor
{
	using namespace System;
	using namespace Aspose::Pdf;
	using Aspose::Pdf::Facades::PdfPageEditor;

	void ChangePdfPageSize(String inputFile, String outputFile)
	{
		auto editor = MakeObject<PdfPageEditor>();
		editor->BindPdf(inputFile);

		editor->set_ProcessPages(MakeArray<int>({ 1 }));
		editor->set_PageSize(PageSize::get_PageLetter());

		editor->Save(outputFile);
	}
} // namespace Facades::Examples::PDF_PageEditor
```

## PDFページを編集します {#edit-pdf-pages}

ページ1を、リジャーディングサイズ、右揃え、90度回転、ズーム1、およびプレゼンテーションタイミング設定で構成します。

1. [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)を作成してください。
1. PDFの入力を[Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)にバインドします。
1. 例示された値を使用して、[PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)を介して処理ページを設定してください。
1. 例示された値を使用して、[PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)を介して水平方向の配置を設定してください。
1. 例示された値を使用して、[PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)を介して遷移タイプを設定してください。
1. 例示値を使用して [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) 経由で遷移時間の設定を行ってください。
1. 例示値を使用して [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) 経由で表示時間の設定を行ってください。
1. 例示値を使用して [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) 経由でページサイズの設定を行ってください。
1. 例示値を使用して [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) 経由で回転の設定を行ってください。
1. 例示値を使用して [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) 経由で拡大率の設定を行ってください。
1. [PdfPageEditor::GetPageRotation()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/getpagerotation/) を使用してページの回転を読み取ってください。
1. [PdfPageEditor::GetPages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/getpages/) を使用してページ数を読み取ってください。
1. 結果として得られた PDF を [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)::`Save()` として保存してください。
1. 例に示された結果または診断メッセージを印刷してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfPageEditor.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/PageSize.h>
#include <iostream>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_PageEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfPageEditor;

void EditPdfPages(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfPageEditor>();
    editor->BindPdf(inputFile);

    editor->set_ProcessPages(MakeArray<int>({1}));
    editor->set_HorizontalAlignment(HorizontalAlignment::Right);
    editor->set_TransitionType(2);
    editor->set_TransitionDuration(5);
    editor->set_DisplayDuration(5);
    editor->set_PageSize(PageSize::get_PageLedger());
    editor->set_Rotation(90);
    editor->set_Zoom(1.0f);
    std::cout << editor->GetPageRotation(1) << std::endl;
    std::cout << editor->GetPages() << std::endl;

    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_PageEditor
```

## PDF のページプロパティの取得 {#get-pdf-page-properties}

ページ1の回転角度、総ページ数、およびトリム・アート・ブリード・クロップ・メディアボックスをテキストレポートに出力します。

1. [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) を作成してください。
1. PDF の入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) でバインドします。
1. [PdfPageEditor::GetPageRotation()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/getpagerotation/) を使用してページの回転を読み取ってください。
1. [PdfPageEditor::GetPages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/getpages/) を使用してページ数を読み取ってください。
1. [PdfPageEditor::GetPageBoxSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/getpageboxsize/) を使用してページボックスを読み取ってください。
1. 収集した値を出力テキストファイルに書き込んでください。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfPageEditor.h>
#include <drawing/rectangle.h>
#include <iostream>
#include <string>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_PageEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfPageEditor;

void GetPdfPageProperties(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfPageEditor>();
    editor->BindPdf(inputFile);
    String report =
        String::Format(u"Page 1 Rotation: {0}\nTotal Pages: {1}\n", editor->GetPageRotation(1), editor->GetPages());
    for (const auto &box : {u"trim", u"art", u"bleed", u"crop", u"media"})
        report += String(box) + u": " + editor->GetPageBoxSize(1, box).ToString() + u"\n";
    std::cout << report << std::endl;
    System::IO::File::WriteAllText(outputFile, report);
}
} // namespace Facades::Examples::PDF_PageEditor
```

## 個々のページの回転の設定 {#set-individual-page-rotations}

ページ1、2、および3にそれぞれ90度、180度、270度の回転を割り当てます。

1. [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) を作成してください。
1. PDF の入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) にバインドします。
1. 例示された値を使用して、[PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) 経由でページの回転を設定してください。
1. 結果の PDF を [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)::`Save()` で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfPageEditor.h>
#include <system/collections/dictionary.h>
#include <system/string.h>

namespace Facades::Examples::PDF_PageEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfPageEditor;

void RotatePages1(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfPageEditor>();
    editor->BindPdf(inputFile);

    auto rotations = MakeObject<System::Collections::Generic::Dictionary<int, int>>();
    rotations->Add(1, 90);
    rotations->Add(2, 180);
    rotations->Add(3, 270);
    editor->set_PageRotations(rotations);

    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_PageEditor
```

## 選択したページを回転させます {#rotate-selected-pages}

ページ1と3を90度回転します。

1. [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) を作成してください。
1. PDF の入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) にバインドします。
1. 例示された値を使用して、[PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) を通じてプロセスページを設定してください。
1. 例示された値を使用して、[PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) を通じて回転を設定してください。
1. [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)::`Save()` を通じて、生成された PDF を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfPageEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_PageEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfPageEditor;

void RotatePages2(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfPageEditor>();
    editor->BindPdf(inputFile);

    editor->set_ProcessPages(MakeArray<int>({1, 3}));
    editor->set_Rotation(90);

    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_PageEditor
```

## PDFページのプロパティの設定 {#set-pdf-page-properties}

ページコンテンツを(100, 100)だけ移動し、ズーム率を2に設定する。

1. [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)を作成してください。
1. PDFの入力を[Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)にバインドする。
1. [PdfPageEditor::MovePosition()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/moveposition/)を使用してページコンテンツを移動してください。
1. サンプル値を使用して[PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)経由でズーム率を設定してください。
1. 結果の PDF を [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)::`Save()` として保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfPageEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_PageEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfPageEditor;

void SetPdfPageProperties(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfPageEditor>();
    editor->BindPdf(inputFile);

    editor->MovePosition(100, 100);
    editor->set_Zoom(2.0f);

    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_PageEditor
```
