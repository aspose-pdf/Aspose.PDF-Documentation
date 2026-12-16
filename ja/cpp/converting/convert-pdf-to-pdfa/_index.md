---
title: "PDF を C++ の PDF/A に変換する"
linktitle: "PDF を PDF/A に変換する"
type: docs
weight: 100
url: /ja/cpp/convert-pdf-to-pdfa/
description: "PDF を PDF/A-1b、PDF/A-3a、または PDF/A-4 に変換し、ロギング、フォント置換、添付ファイル、自動タギングを実行する。"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PDF を C++ を使用して PDF/A にエクスポートする"
Abstract: "PDF/A 出力を、変換レポート、およびオプションのフォント置換、添付ファイル埋め込み、または自動タギングを用いて作成する。別途の例では、変換済みの PDF を保存せずに PDF/A-1b を検証する。"
---

ログ記録、フォント置換、添付ファイル、および自動タグ付け機能を備え、PDFをPDF/A-1b、PDF/A-3a、またはPDF/A-4に変換します。

これらの関数を実行する前に、Aspose.PDF for C++ SDKを設定してください。既存の入力ファイルと書き込み可能な出力先パスを渡し、必要な出力ディレクトリはあらかじめ作成してください。各関数は独立した例であり、そのオプションは他の例に引き継がれません。

変換例では`ConvertErrorAction::Delete`を使用しており、選択された規格に対応できない要素を削除できます。変換ログを確認し、保存されたPDFの準拠性を検証してください。これらの例は`Convert()`の戻り値をチェックしません。

## PDFをPDF/A-1bに変換します

PDF_A_1Bに変換し、出力PDFと同じディレクトリに.log.xml変換レポートを書き出します。

1. 入力PDFを[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)として開いてください。
1. `outputFile` から `.log.xml` レポートのパスを導出します。
1. [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) に対して `PdfFormat::PDF_A_1B` を選択し、`ConvertErrorAction::Delete` を使用してください。
1. 結果を [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfA(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(logFile, PdfFormat::PDF_A_1B, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## 欠落しているフォントを置換します

AgencyFB を検索します。見つからない場合は、PDF/A-1b に変換する前に、AgencyFB から Arial への SimpleFontSubstitution を登録します。Arial がインストールされていることを確認してください。

1. [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/) で AgencyFB を検索します。見つからない場合は、AgencyFB から Arial への [SimpleFontSubstitution](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/simplefontsubstitution/) を追加します。
1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開いてください。
1. 変換レポートのパスを算出し、`PdfFormat::PDF_A_1B` を選択します。
1. 選択されたフォーマットおよび `ConvertErrorAction::Delete` を使用して [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) を呼び出してください。
1. 結果を [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Exceptions/FontNotFoundException.h>
#include <Aspose.PDF.Cpp/CommonData/Text/Fonts/FontSubstitutions/SimpleFontSubstitution.h>
#include <Aspose.PDF.Cpp/CommonData/Text/Fonts/FontSubstitutions/FontSubstitutionCollection.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfAWithFontSubstitution(String inputFile, String outputFile)
	{
		try {
			Aspose::Pdf::Text::FontRepository::FindFont(u"AgencyFB");
		}
		catch (FontNotFoundException&) {
			Aspose::Pdf::Text::FontRepository::get_Substitutions()->Add(MakeObject<Aspose::Pdf::Text::SimpleFontSubstitution>(u"AgencyFB", u"Arial"));
		}
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(logFile, PdfFormat::PDF_A_1B, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## 添付ファイルを使用して PDF の変換

添付ファイルを開き、元のファイル名と説明「画像添付ファイル」で埋め込み、その後 PDF_A_3A に変換します。保存まで添付ファイルのストリームを有効な状態に保ちます。

1. 入力を PDF として開きます。[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 変換レポートのパスを導出し、`attachmentFile` を読み取り専用ストリームとして開きます。
1. 元の添付ファイル名で [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) を作成し、ドキュメントの [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) に追加してください。
1. [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) を使用して `PdfFormat::PDF_A_3A` に変換してください。
1. 結果を [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <system/io/file.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfAWithAttachment(String inputFile, String attachmentFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		auto attachment = System::IO::File::OpenRead(attachmentFile);
		auto attachmentName = System::IO::Path::GetFileName(attachmentFile);
		document->get_EmbeddedFiles()->Add(MakeObject<FileSpecification>(attachment, attachmentName, u"Image attachment"));
		document->Convert(logFile, PdfFormat::PDF_A_3A, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## 自動タグ付けを有効化します

PDF_A_1B用のPdfFormatConversionOptionsを設定し、AutoTaggingSettingsを有効化したうえで、変換前にHeadingRecognitionStrategy::Autoを選択してください。

1. 入力PDFを[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)として開いてください。
1. レポートパス、`PDF_A_1B`、および`ConvertErrorAction::Delete`を使用して[PdfFormatConversionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformatconversionoptions/)を作成してください。
1. [AutoTaggingSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf/autotaggingsettings/)を作成し、`EnableAutoTagging`を`true`に設定した上で`HeadingRecognitionStrategy::Auto`を選択してください。
1. タグ付け設定を変換オプションに割り当て、そのオプションを[Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/)に渡します。
1. 結果を[Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/AutoTaggingSettings.h>
#include <Aspose.PDF.Cpp/PdfToMarkdown/MarkdownOptions/HeadingRecognitionStrategy.h>
#include <Aspose.PDF.Cpp/PdfFormatConversionOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfAWithAutomaticTagging(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		auto options = MakeObject<PdfFormatConversionOptions>(logFile, PdfFormat::PDF_A_1B, ConvertErrorAction::Delete);
		auto tagging = MakeObject<AutoTaggingSettings>();
		tagging->set_EnableAutoTagging(true);
		tagging->set_HeadingRecognitionStrategy(HeadingRecognitionStrategy::Auto);
		options->set_AutoTaggingSettings(tagging);
		document->Convert(options);
		document->Save(outputFile);
	}
}
```

## PDF を PDF/A-4 に変換する

最初に PDF バージョン 2.0 に変換した後、PDF_A_4 に変換します。この例では、それぞれ .pdf20.log.xml および .log.xml レポートを別々に書き出します。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開いてください。
1. `outputFile` から、別々の `.pdf20.log.xml` および `.log.xml` レポートのパスを導出します。
1. `ConvertErrorAction::Delete` を使用して、`PdfFormat::v_2_0` に対して [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) を呼び出し、次に `PdfFormat::PDF_A_4` に対して同様に呼び出してください。
1. 結果を [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfA4(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(System::IO::Path::ChangeExtension(outputFile, u".pdf20.log.xml"), PdfFormat::v_2_0, ConvertErrorAction::Delete);
		document->Convert(logFile, PdfFormat::PDF_A_4, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## PDF/A-1b の準拠を検証する

PDF_A_1B に対して Validate() を呼び出し、そのブール型の結果を出力します。ここで outputFile は検証レポートのパスであり、PDF ファイルではありません。この例では入力された PDF を変更または保存しません。

1. 入力された PDF を開いてください。
1. 検証レポートのパスおよび [PdfFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/)::PDF_A_1B を指定して [Document::Validate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/validate/) を呼び出してください。
1. 検証が成功したかどうかを出力してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <iostream>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ValidatePdfA(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		const bool isValid = document->Validate(outputFile, PdfFormat::PDF_A_1B);
		std::cout << (isValid ? "Conforms to PDF/A." : "Does not conform to PDF/A.") << std::endl;
	}
}
```

## 関連する変換ガイド

- [PDF 変換](/pdf/ja/cpp/converting/)
- [PDF/A コンプライアンス情報を削除](/pdf/ja/cpp/convert-pdfa-to-pdf/)
