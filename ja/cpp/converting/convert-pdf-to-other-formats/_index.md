---
title: "C++を使用してPDFを他のファイル形式に変換する"
linktitle: "PDFを他の形式に変換する"
type: docs
weight: 90
url: /ja/cpp/convert-pdf-to-other-formats/
description: "PDFをEPUB、TeX、テキスト、XPS、XML、Markdown、およびMobiXMLにエクスポートする。"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++を使用してPDFを他の形式にエクスポートする"
Abstract: "書式固有の保存オプションまたはSaveFormat値を使用してPDFをエクスポートする。テキストの例ではページ1のみを処理するのに対し、XMLの例ではタグ付けされたPDF入力を前提としています。"
---

PDFをEPUB、TeX、テキスト、XPS、XML、Markdown、およびMobiXMLにエクスポートします。

これらの関数を実行する前に、Aspose.PDF for C++ SDKを設定してください。既存の入力ファイルと書き込み可能な出力先パスを渡し、必要な出力ディレクトリを事前に作成してください。各関数は独立した例であり、そのオプションは他の例に引き継がれません。

## PDFをEPUBに変換

SaveFormat::Epubを使用し、SDKのデフォルトのEPUBエクスポート設定で実行します。

1. PDFを[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)として開いてください。
1. 下図に示す[SaveFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/)を選択してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) を含むドキュメントをエクスポートしてください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SaveFormat.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToEpub(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		document->Save(outputFile, SaveFormat::Epub);
	}
}
```

## PDF を TeX に変換します

PDF を TeXSaveOptions を使用して保存します。

1. 入力ファイル PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開いてください。
1. [TeXSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/texsaveoptions/) を作成してください。
1. 出力パスとオプションを指定して、結果を [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) として保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/TeXSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToTex(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<TeXSaveOptions>();
		document->Save(outputFile, options);
	}
}
```

## 最初のページからテキストのエクスポート

TextDeviceを使用して、入力ストリームのページ1のみを処理します。入力には少なくとも1ページが含まれている必要があります。この例では、その後のページからテキストを抽出しません。

1. 入力PDFを開き、[TextDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/textdevice/)を作成してください。
1. 出力FileStreamをcreateモードで開いてください。
1. Pages[1]とストリームを[TextDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/textdevice/)::Process()に渡し、その後ストリームを閉じてください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/TextDevice.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Devices;

void ConvertPdfToText(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto device = MakeObject<TextDevice>();
	auto output = MakeObject<System::IO::FileStream>(outputFile, System::IO::FileMode::Create);
	device->Process(document->get_Pages()->idx_get(1), output);
	output->Close();
}
}
```

## PDFをXPSに変換します

XpsSaveOptions::UseEmbeddedTrueTypeFonts を保存前に true に設定します。

1. 入力PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開いてください。
1. [XpsSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xpssaveoptions/) を作成してください。
1. [XpsSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xpssaveoptions/) 内で `UseEmbeddedTrueTypeFonts` を `true` に設定してください。
1. 出力パスとオプションを渡して、[Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) を使用して結果を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/XpsSaveOptions.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXps(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto options = MakeObject<XpsSaveOptions>();
	options->set_UseEmbeddedTrueTypeFonts(true);
	document->Save(outputFile, options);
}
}
```

## タグ付きPDF を XML に変換します

タグ付けされたPDF入力を使用して、SaveFormat::Xmlを適用します。これはドキュメントのエクスポート例であり、OCRワークフローまたは任意のXMLスキーママッピングではありません。

1. PDFを[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)として開いてください。
1. 以下の[SaveFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/)を選択してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)でドキュメントをエクスポートしてください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SaveFormat.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXml(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	document->Save(outputFile, SaveFormat::Xml);
}
}
```

## PDFをMarkdownに変換します

MarkdownSaveOptionsにおいて、ResourcesDirectoryNameをimages、UseImageHtmlTagをtrueに設定します。

1. 入力を開きます PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として。
1. [MarkdownSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/markdownsaveoptions/) を作成してください。
1. `ResourcesDirectoryName` を [MarkdownSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/markdownsaveoptions/) 内の `u"images"` に設定してください。
1. `UseImageHtmlTag` を [MarkdownSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/markdownsaveoptions/) 内の `true` に設定してください。
1. 結果を [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存し、出力パスとオプションを渡してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PdfToMarkdown/MarkdownOptions/MarkdownSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToMarkdown(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<MarkdownSaveOptions>();
		options->set_ResourcesDirectoryName(u"images");
		options->set_UseImageHtmlTag(true);
		document->Save(outputFile, options);
	}
}
```

## PDF を MobiXML に変換します

SaveFormat::MobiXmlを使用してMobiXMLコンテンツをエクスポートします。

1. PDFを[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)として開いてください。
1. 下図に示す[SaveFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/)を選択してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)でドキュメントをエクスポートしてください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SaveFormat.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToMobiXml(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		document->Save(outputFile, SaveFormat::MobiXml);
	}
}
```

## 関連する変換ガイド

- [PDF の変換](/pdf/ja/cpp/converting/)
