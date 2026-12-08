---
title: "C++ で PDF ドキュメントを作成します"
linktitle: "PDF ドキュメントの作成"
type: docs
weight: 10
url: /ja/cpp/create-pdf-document/
description: "テキストから PDF ドキュメントを作成し、Aspose.PDF for C++ を使用して Tesseract OCR でスキャンした PDF を検索可能にします。"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++ によるテキスト PDF および検索可能なスキャンドキュメントの作成"
Abstract: "Aspose.PDF for C++ を含むテキストを備えた PDF ページを作成する方法を学びます。スキャンした PDF に検索可能なテキストを追加するには、外部の Tesseract hOCR コールバックを使用するか、ページを画像としてレンダリングし、Tesseract PDF の出力を統合します。"
---

テキストから PDF ドキュメントを作成し、Aspose.PDF for C++ を使用して Tesseract OCR でスキャンした PDF を検索可能にします。

以下の例では、以下の3つのワークフローを説明しています。新しいドキュメントの作成、hOCR コールバックによる OCR テキストの追加、レンダリングされたページからドキュメントを再構築する方法です。各関数は出力 PDF のパスを `outputFile` 経由で受け取ります。OCR の例では、既存の PDF を `inputFile` 経由で受け取ることも可能です。

## テキストを含む PDF の作成

次の例は、PDF を作成し、その中に **Hello World!** を含みます。`outputFile` パラメータは、出力先の PDF パスを指定します。新しい `Document` はページを含まないため、テキストを追加する前にページを追加する必要があります。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)を作成してください。
1. [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) を通じてページを追加してください。
1. ページの段落に、Hello World! を含む [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) を追加してください。
1. 結果を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateNewDocument(String outputFile) {
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Hello World!"));
    document->Save(outputFile);
}
```

## hOCRコールバック付きの検索可能PDFの作成

Tesseractと必要な言語データを個別にインストールします。コールバックは外部のOCR実行ファイルを呼び出します；Aspose.PDFはそのhOCR出力を消費して、スキャンされたPDFに検索可能なテキストを追加します。hOCRには認識されたテキストと、その画像内における位置情報が含まれています。

`tesseractExecutable`にインストールされた実行ファイルを、`language`にインストールされた言語コード（例：`eng`）を設定します。`tessdata`には言語データディレクトリのパスを設定します。この例では、そのパスを`TESSDATA_PREFIX`を通じてTesseractに渡しています。

`CreateSearchablePdf` 関数はスキャンされた PDF を開き、`Convert(callback, true)` に `Document::CallBackGetHocr` コールバックを渡します。このコールバックは、指定された各画像を一時的なビットマップに書き込み、Tesseract の処理が完了するまで待機します。このコールバックのクリーンアップオブジェクトは、コールバックの返却時または例外発生時に、ビットマップおよび hOCR ファイルを削除します。

1. Tesseract 実行可能ファイルのパスと、インストール済みの OCR 言語コードを指定してください。
1. 画像を一時的なビットマップとして保存する `Document::CallBackGetHocr` コールバックを作成してください。
1. Tesseract を実行して hOCR を生成し、その終了コードを確認してください。
1. hOCR 出力を読み取り、一時ファイルをクリーンアップします。
1. 入力PDFを[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)として開いてください。
1. コールバック付きで [Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) を呼び出し、返された結果を確認してください。
1. 結果を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <filesystem>
#include <functional>
#include <system/diagnostics/process.h>
#include <system/diagnostics/process_start_info.h>
#include <system/diagnostics/process_window_style.h>
#include <system/console.h>
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/path.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>

using namespace System;
using namespace Aspose::Pdf;

void CreateSearchablePdf(String inputFile, String outputFile)
{
	String tesseractExecutable ( u"C:\\Program Files\\Tesseract-OCR\\tesseract.exe");
	String language ( u"eng");

    Document::CallBackGetHocr callback(
        std::function<String(const SharedPtr<System::Drawing::Image>&)>(
        [tesseractExecutable, language](const SharedPtr<System::Drawing::Image>& image) {
            const auto tempFile = System::IO::Path::GetTempFileNameSafe();
            struct TemporaryFiles {
                String path;
                ~TemporaryFiles() {
                    std::error_code error;
                    std::filesystem::remove(std::filesystem::path(path.ToWCS()), error);
                    std::filesystem::remove(std::filesystem::path((path + u".hocr").ToWCS()), error);
                }
            } cleanup{tempFile};
            auto bitmap = MakeObject<System::Drawing::Bitmap>(image);
            bitmap->Save(tempFile, System::Drawing::Imaging::ImageFormat::get_Bmp());
            const auto arguments = String::Format(u"\"{0}\" \"{0}\" -l \"{1}\" hocr", tempFile, language);
            auto info = MakeObject<Diagnostics::ProcessStartInfo>(tesseractExecutable, arguments);
			const String tessdata(u"C:\\Program Files\\Tesseract-OCR\\tessdata");
			info->get_EnvironmentVariables()->Add(u"TESSDATA_PREFIX", tessdata);
            info->set_UseShellExecute(false);
            info->set_CreateNoWindow(false);
            info->set_WindowStyle(Diagnostics::ProcessWindowStyle::Normal);
            auto process = Diagnostics::Process::Start(info);
            if (process == nullptr) {
                throw InvalidOperationException(u"Could not start Tesseract.");
            }
            process->WaitForExit();
            if (process->get_ExitCode() != 0) {
                throw InvalidOperationException(u"Tesseract failed to generate hOCR.");
            }
            return System::IO::File::ReadAllText(tempFile + u".hocr");
        }));
    auto document = MakeObject<Document>(inputFile);
    if (!document->Convert(callback, true)) {
        throw InvalidOperationException(u"Searchable PDF conversion failed.");
    }
    document->Save(outputFile);
}
```

## レンダリングされたページから検索可能なPDFの作成

`CreateSearchablePdf2`の例では、TesseractのPDF出力をhOCRコールバックの代わりに使用しています。各ソースページを600 DPIでPNG画像としてレンダリングし、Tesseractを実行してその画像用の検索可能なPDFを作成した上で、ページ順に生成されたPDFを統合します。出力はレンダリングされた画像から再構築されるため、このワークフローでは既存のインタラクティブ要素やドキュメント構造は保持されません。

例を実行する前に、Tesseractと必要な言語データをインストールしてください。`tesseractExecutable`、`language`、`tessdata`を、ご自身の環境に合わせて更新してください。出力ディレクトリは事前に存在しており、書き込み可能でなければなりません。この例では、そのディレクトリ内にある`page.png`および`page.pdf`を再利用します。これらの名前のファイルを含まない専用ディレクトリを使用し、実行が重複しないようにしてください。一時ファイルは各成功した統合後に削除されますが、処理が失敗した場合は残る場合があります。

1. 入力PDFを[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)として開いてください。
1. 解像度600 DPIの`PngDevice`を作成してください。
1. 出力ディレクトリ内に一時ファイルのパスを設定してください。
1. 結合された結果用の空のドキュメントを作成してください。
1. 各ページを一時的なPNGファイルとしてレンダリングし、出力ストリームを閉じてください。
1. Tesseractを`pdf`オプションで実行し、終了コードを確認してください。
1. 生成されたページPDFを結果ドキュメントに統合します。
1. 一時的な画像およびページPDFを削除してください。
1. 結合可能な検索可能ファイル PDF を `outputFile` に保存してください。

```cpp
#include <filesystem>
#include <functional>
#include <system/diagnostics/process.h>
#include <system/diagnostics/process_start_info.h>
#include <system/diagnostics/process_window_style.h>
#include <system/console.h>
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/path.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>

using namespace System;
using namespace Aspose::Pdf;

void CreateSearchablePdf2(String inputFile, String outputFile)
{
	String tesseractExecutable ( u"C:\\Program Files\\Tesseract-OCR\\tesseract.exe");
	String language (u"eng");
	String tessdata(u"C:\\Program Files\\Tesseract-OCR\\tessdata");

	auto document = MakeObject<Document>(inputFile);
	auto pngDevice = MakeObject<Aspose::Pdf::Devices::PngDevice>(MakeObject<Aspose::Pdf::Devices::Resolution>(600));
	String outputDirectory = System::IO::Path::GetDirectoryName(outputFile);
    String tempImage = System::IO::Path::Combine(outputDirectory, u"page.png");
    String tempDoc = System::IO::Path::Combine(outputDirectory, u"page");
    String tempPdf = System::IO::Path::Combine(outputDirectory, u"page.pdf");
    String tempLog = System::IO::Path::Combine(outputDirectory, u"page.log");

	auto resultDocument = MakeObject<Document>();
	const auto arguments = String::Format(u"\"{0}\" \"{1}\" -l {2} --tessdata-dir \"{3}\" pdf", tempImage, tempDoc, language, tessdata);
	System::Console::WriteLine(u"Running Tesseract with arguments: " + arguments);
	for (const auto& page : document->get_Pages())
	{
		auto stream = System::IO::File::OpenWrite(tempImage);
		pngDevice->Process(page, stream);
		stream->Close();

		auto info = MakeObject<Diagnostics::ProcessStartInfo>(tesseractExecutable, arguments);
		info->set_UseShellExecute(false);
		info->set_CreateNoWindow(true);
		info->set_WindowStyle(Diagnostics::ProcessWindowStyle::Normal);
		auto process = Diagnostics::Process::Start(info);
		if (process == nullptr) {
		    throw InvalidOperationException(u"Could not start Tesseract.");
		}
		process->WaitForExit();
		if (process->get_ExitCode() != 0) {
		    throw InvalidOperationException(u"Tesseract failed to generate hOCR.");
		}

		resultDocument->Merge(MakeArray<String>({ tempPdf }));

		System::IO::File::Delete(tempImage);
		System::IO::File::Delete(tempPdf);
	}

	resultDocument->Save(outputFile);
}
```
