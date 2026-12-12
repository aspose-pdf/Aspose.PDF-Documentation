---
title: "他のファイル形式をC++でPDFに変換する"
linktitle: "他のファイル形式をPDFに変換する"
type: docs
weight: 80
url: /ja/cpp/convert-other-files-to-pdf/
description: "テキスト、LaTeX、Markdown、PostScript、XPS、XMLをXSL-FOスタイルシートを用いてPDFに変換する（Aspose.PDF for C++を使用）。"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "テキスト、LaTeX、Markdown、XPSをC++でPDFに生成する"
Abstract: "プレーンテキストまたは整形済みテキスト、LaTeX、Markdown、PostScript、XPS、XMLをAspose.PDF for C++を用いてPDFに作成する方法を学ぶ。サンプルにはページ区切り、カスタムPostScriptフォントフォルダ、XSL-FOスタイルシートを用いたXMLの変換が含まれる。"
---

Aspose.PDF for C++ を使用して、テキスト、マークアップ、ページ記述フォーマットから PDF ドキュメントを作成します。LaTeX、Markdown、PostScript、XPS、およびXML の各フォーマットに対して、XSL-FO スタイルシートを使用した特定のフォーマット用のロードオプションを利用したり、テキストファイルから PDF 段落を構築したりできます。

## プレーンテキストを PDF に変換する

テキストファイル全体を読み取り、その内容を PDF のテキストフラグメントとして配置する。

1. System::IO::File::ReadAllText() を使用して入力ファイルを読み取ってください。
1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を空の状態で作成し、[Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) を使用してページを追加してください。
1. テキストを含む [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) を作成してください。
1. フラグメントをページの[Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/)コレクションに追加してください。
1. 出力ファイルを[Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)で保存してください。

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertTextToPDF(String path_infile, String path_outfile)
{
	String content = System::IO::File::ReadAllText(path_infile);
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();
	auto text = MakeObject<TextFragment>(content);
	auto paragraphs = page->get_Paragraphs();
	paragraphs->Add(text);
	document->Save(path_outfile);
}
}
```

## 改ページ付きの整形済みテキストの変換

固定幅フォントと明示的なフォームフィードマーカーを使用して、テキストファイルを1行ずつ処理します。

Courier Newが利用可能であることを確認してください。フォームフィードで始まる行は改ページマーカーとして扱われ、その行のその他のテキストは追加されません。このようなマーカーでは、ページ数がすでに3より大きい場合、処理が停止します。

1. 入力ファイルをSystem::IO::File::ReadAllLines()で読み込んでください。
1. 空の [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成し、[Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) 付きのページを追加してください。
1. 左右の余白を設定し、[PageInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/pageinfo/) を通じて12ポイントの Courier New フォントを構成してください。
1. 行を走査し、先頭に改ページ文字（フォームフィード文字）が含まれているかを確認してください。
1. 改ページ文字（フォームフィードマーカー）が見つかった場合、ソースのページ数制限ガードに従い、ページを追加して書式を再適用してください。
1. 他の行については、[TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) をページに追加します。
1. 出力ファイルを [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) を使用して保存してください。

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertTextPreformattedToPdf(String path_infile, String path_outfile)
{
	// Read the text file as array of string
	auto lines = System::IO::File::ReadAllLines(path_infile);

	// Instantiate a Document object by calling its empty constructor
	auto document = MakeObject<Document>();

	// Add a new page in Pages collection of Document
	auto page = document->get_Pages()->Add();

	// Set left and right margins for better presentation
	page->get_PageInfo()->get_Margin()->set_Left(20);
	page->get_PageInfo()->get_Margin()->set_Right(10);
	page->get_PageInfo()->get_DefaultTextState()->set_Font(FontRepository::FindFont(u"Courier New"));
	page->get_PageInfo()->get_DefaultTextState()->set_FontSize(12);

	for (int index = 0; index < lines->get_Length(); index++)
	{
		// check if line contains "form feed" character
		// see https://en.wikipedia.org/wiki/Page_break
		auto line = lines->idx_get(index);
		if (line.StartsWith(u"\x0c"))
		{
			if (document->get_Pages()->get_Count() > 3) break;
			page = document->get_Pages()->Add();
			// Set left and right margins for better presentation
			page->get_PageInfo()->get_Margin()->set_Left(20);
			page->get_PageInfo()->get_Margin()->set_Right(10);
			page->get_PageInfo()->get_DefaultTextState()->set_Font(FontRepository::FindFont(u"Courier New"));
			page->get_PageInfo()->get_DefaultTextState()->set_FontSize(12);
		}
		else
		{
			// Create an instance of TextFragment and
			// pass the line to its constructor as argument
			auto text = MakeObject<TextFragment>(line);

			// Add a new text paragraph in paragraphs collection and pass the TextFragment object
			page->get_Paragraphs()->Add(text);
		}
	}

	// Save resultant PDF file
	document->Save(path_outfile);
}
}
```

## LaTeXをPDFに変換する

LaTeXソースをフォーマット固有のオプションで読み込み、PDFとして保存します。

1. [TeXLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/texloadoptions/)を作成してください。
1. 入力ファイルパスと読み込みオプションを使用して[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)を構築します。
1. 出力ファイルを[Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/TeXLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertLaTeXtoPDF(String path_infile, String path_outfile)
	{
		auto options = MakeObject<TeXLoadOptions>();
		auto document = MakeObject<Document>(path_infile, options);
		document->Save(path_outfile);
	}
}
```

## MarkdownをPDFに変換する

マークダウンソースをフォーマット固有のオプションで読み込み、PDFとして保存します。

1. [MdLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/mdloadoptions/)を作成してください。
1. 入力ファイルのパスと読み込みオプションを使用して[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)を構築します。
1. 出力ファイルを[Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/MdLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ConvertMarkdownToPDF(String path_infile, String path_outfile)
{
    auto options = MakeObject<MdLoadOptions>();
    auto document = MakeObject<Document>(path_infile, options);
    document->Save(path_outfile);
}
```

## PostScriptをPDFに変換します

PostScriptソースをフォーマット固有のオプションで読み込み、PDFとして保存します。

1. [PsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/psloadoptions/) を作成してください。
1. 入力ファイルのパスと読み込みオプションを使用して [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を構築します。
1. 出力ファイルを [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PsLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertPostscriptToPDF(String path_infile, String path_outfile)
{
	auto options = MakeObject<PsLoadOptions>();
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## カスタムフォントフォルダを使用して PostScript の変換

PostScript ファイルを読み込む際にフォント検索フォルダを指定します。

サンプルの Windows フォルダのパスを、ご使用のシステムで利用可能なディレクトリに置き換えます。ソースファイル名と関数は、提供されたサンプルの誤字脱字「avdanced」をそのまま保持します。

1. [PsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/psloadoptions/)を作成してください。
1. フォントフォルダのパスを含む配列を作成してください。
1. その配列をFontsFoldersに割り当てます。
1. 入力パスとオプションから[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)を構築します。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)を使用して出力ファイルを保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PsLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertPostscriptToPDFAvdanced(String path_infile, String path_outfile)
{
	auto options = MakeObject<PsLoadOptions>();
	auto folders = MakeArray<String>({ String(u"E:\\Samples\\Conversion\\Fonts"), String(u"C:\\tmp\\") });

	options->set_FontsFolders(folders);

	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## XPSをPDFに変換します

XPS のソースをフォーマット固有のオプションで読み込み、PDF として保存します。

1. [XpsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xpsloadoptions/) を作成してください。
1. 入力ファイルのパスと読み込みオプションを使用して [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を構築します。
1. 出力ファイルを [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/XpsLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertXPStoPDF(String path_infile, String path_outfile)
	{
		auto options = MakeObject<XpsLoadOptions>();
		auto document = MakeObject<Document>(path_infile, options);
		document->Save(path_outfile);
	}
}
```

## XML を XSL-FO スタイルシートで変換します {#convert-xml-with-an-xsl-fo-stylesheet}

XslFoLoadOptions を介して、関連付けられた XSLT スタイルシートを使用して XML を読み込みます。

は、XML および対応する XSLT ファイルの両方を提供します。パス置換では小文字の .xml を想定しています。パースエラーは、直ちに例外を送出するように設定されています。

1. 入力パス内の .xml を .xslt に置き換えることで、スタイルシートパスを導出します。
1. スタイルシートパスを使用して [XslFoLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xslfoloadoptions/) を作成してください。
1. ParsingErrorsHandlingType を ThrowExceptionImmediately に設定してください。
1. XML のパスおよびオプションから [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を構築します。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) を使用して出力ファイルを保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/XslFoLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertXSLFO_to_PDF(String path_infile, String path_outfile)
	{
		String infilenameXSL = path_infile.Replace(u".xml", u".xslt");
		// Instantiate XslFoLoadOption object
		auto options = MakeObject<XslFoLoadOptions>(infilenameXSL);

		// Set error handling strategy
		options->ParsingErrorsHandlingType = XslFoLoadOptions::ParsingErrorsHandlingTypes::ThrowExceptionImmediately;
		// Create Document object
		auto document = MakeObject<Document>(path_infile, options);
		document->Save(path_outfile);
	}
}
```
