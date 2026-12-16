---
title: C++ で LowCode を使って PDF を処理する
linktitle: LowCode PDF 処理
type: docs
weight: 220
url: /ja/cpp/lowcode-pdf-processing/
description: PDF の変換、統合、直列化、暗号化、署名、テキスト抽出、フォームフィールドの平坦化、および表の追加を、C++ LowCode API で実行します。
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ LowCode API を使用した PDF の変換および処理
Abstract: ファイルの入出力の設定方法と、Aspose.PDF for C++ LowCode プロセッサを使用した PDF 処理の実行方法を学びます。サンプルでは、DOCX の変換、テキスト抽出、フォームの平坦化、直列化、暗号化、署名、表の生成、および統合について解説しています。
---

[Aspose::Pdf::LowCode](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/) 名前空間は、一般的な PDF タスク向けのプロセッサを提供します。プロセッサとそのオプションを作成し、[FileDataSource](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/filedatasource/), を使って入力パスと出力パスを登録してから、`Process()` を呼び出します。テキスト抽出は、その内容を [ResultContainer](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/resultcontainer/). を通じて返します。

プロジェクトを Aspose.PDF for C++ で設定し、関連するソースコードを追加してライセンスを適用し、ファイルパスを指定して例の関数を呼び出してください。入力パスと出力パスは異なるものを使用し、ファイルを書き込む例を実行する前に、出力ディレクトリを作成してください。

## PDF を DOCX に変換

PDF を DOCX 出力フォーマットを使用して Word ドキュメントに変換します。

1. [DocConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/docconverter/) および [PdfToDocOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/pdftodocoptions/). を作成してください。
2. 保存形式を`SaveFormat::DocX`に設定してください。
3. 入力PDFのパスと出力`.docx`のパスを追加し、その後`Process()`を呼び出してください。

```cpp
#include <Aspose.PDF.Cpp/LowCode/DocConverter/DocConverter.h>
#include <Aspose.PDF.Cpp/LowCode/DocConverter/PdfToDocOptions.h>
#include <Aspose.PDF.Cpp/SaveFormat.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void ConvertPdfToDocx(String inputFile, String outputFile)
    {
        auto processor = MakeObject<DocConverter>();
        auto options = MakeObject<PdfToDocOptions>();
        options->set_SaveFormat(SaveFormat::DocX);
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

## PDF からテキストの抽出

PDF からテキストを読み取り、各結果をコンソールに出力します。

1. [TextExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/textextractor/) および [TextExtractorOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/textextractoroptions/). を作成してください。
2. 入力 PDF のパスを追加し、`Process()` を呼び出してください。
3. 結果のコレクションを繰り返し処理し、`ToString()`を使用して各結果を出力してください。

```cpp
#include <Aspose.PDF.Cpp/LowCode/TextExtractor/TextExtractor.h>
#include <Aspose.PDF.Cpp/LowCode/TextExtractor/TextExtractorOptions.h>
#include <Aspose.PDF.Cpp/LowCode/ResultContainer.h>
#include <Aspose.PDF.Cpp/LowCode/IOperationResult.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>
#include <system/console.h>
#include <system/collections/list.h>
namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void ExtractPdfText(String inputFile)
    {
        auto processor = MakeObject<TextExtractor>();
        auto options = MakeObject<TextExtractorOptions>();
        options->AddInput(MakeObject<FileDataSource>(inputFile));

        // Text extraction returns text through the result collection.
        auto results = processor->Process(options);
        for (const auto& result : results->get_ResultCollection())
        {
            Console::WriteLine(result->ToString());
        }
    }
}
```

## すべての PDF フォームフィールドを平坦化する

filled PDF フォームのすべてのフィールドを平坦化し、その表示 appearance をページのコンテンツに組み込みます。

1. [FormFlattener](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/formflattener/) および [FormFlattenAllFieldsOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/formflattenallfieldsoptions/). を作成してください。
2. 満杯の PDF フォームと出力 PDF パスを追加してください。
3. `Process()` を呼び出して、フラット化されたフォームを保存してください。

```cpp
#include <Aspose.PDF.Cpp/LowCode/FormFlattener/FormFlattener.h>
#include <Aspose.PDF.Cpp/LowCode/FormFlattener/FormFlattenAllFieldsOptions.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void FlattenFormFields(String inputFile, String outputFile)
    {
        auto processor = MakeObject<FormFlattener>();
        // Use a PDF containing filled form fields as input.
        auto options = MakeObject<FormFlattenAllFieldsOptions>();
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

## PDFを線形化する

線形化されたコピーを保存して、PDF をプログレッシブロードに備えて準備してください。

1. [Optimizer](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/optimizer/) および [OptimizeOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/optimizeoptions/). を作成してください。
2. 入力と出力のPDFパスを追加してください。
3. PDF を線形化された形式で書き込むために `Process()` を呼び出してください。

```cpp
#include <Aspose.PDF.Cpp/LowCode/Optimizer/Optimizer.h>
#include <Aspose.PDF.Cpp/LowCode/Optimizer/OptimizeOptions.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void OptimizePdf(String inputFile, String outputFile)
    {
        auto processor = MakeObject<Optimizer>();
        // OptimizeOptions requests document linearization.
        auto options = MakeObject<OptimizeOptions>();
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

## PDF を AES-256 で暗号化する

PDF を所有者パスワードとユーザー パスワードで保護し、ForbidAll プリセットを使用してユーザーの権限を制限します。

1. [Security](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/security/) プロセッサを作成してください。
2. オーナーとユーザーのパスワード、ForbidAll特権プリセット、AES-256アルゴリズムを使用して [EncryptionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/encryptionoptions/) を作成してください。
3. 入力と出力のPDFパスを追加し、その後`Process()`を呼び出してください。
4. 最初の操作結果を読み取り、`ToFile()` によって返された出力パスを出力してください。

```cpp
#include <Aspose.PDF.Cpp/LowCode/Security/Security.h>
#include <Aspose.PDF.Cpp/LowCode/Security/EncryptionOptions.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <Aspose.PDF.Cpp/LowCode/ResultContainer.h>
#include <Aspose.PDF.Cpp/LowCode/IOperationResult.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileResult.h>
#include <system/string.h>
#include <system/console.h>
#include <system/collections/list.h>
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void EncryptPdf(String inputFile, String outputFile, String ownerPassword, String userPassword)
    {
        auto processor = MakeObject<Aspose::Pdf::LowCode::Security>();
        auto options = MakeObject<EncryptionOptions>(ownerPassword, userPassword,
            Aspose::Pdf::Facades::DocumentPrivilege::get_ForbidAll(),
            Aspose::Pdf::CryptoAlgorithm::AESx256);
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        auto result = processor->Process(options)->get_ResultCollection()->idx_get(0);
        Console::WriteLine(u"Encrypted PDF saved to: " + result->ToFile());
    }
}
```

## PDF に表示可能なデジタル署名の追加

PDF の最初のページに署名し、指定された矩形内に明示的な署名を挿入してください。PDF（少なくとも1ページあり、秘密鍵を含むPFXまたはP12証明書）を使用してください。

1. [Signature](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/signature/) プロセッサを作成し、[SignOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/signoptions/) を証明書のパスとパスワードで初期化してください。
2. ページ番号を1に設定し、署名の表示を有効にして、矩形領域と署名理由を指定してください。
3. 入力と出力のPDFパスを追加し、その後、署名済みのPDFを保存するために`Process()`を呼び出してください。

```cpp
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <Aspose.PDF.Cpp/LowCode/Signature/Signature.h>
#include <Aspose.PDF.Cpp/LowCode/Signature/SignOptions.h>
#include <Aspose.PDF.Cpp/LowCode/IDataSource.h>
#include <system/string.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void SignPdf(String inputFile, String outputFile, String certificateFile, String certificatePassword)
    {
        auto processor = MakeObject<Signature>();
        // Supply a PFX/P12 certificate containing the private key.
        auto options = MakeObject<SignOptions>(certificateFile, certificatePassword);
        options->set_PageNumber(1);
        options->set_Visible(true);
        options->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(50, 50, 250, 120));
        options->set_Reason(u"Document approval");
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

## PDF に表の追加

既存のPDFに、1つの見出し行と1つのデータ行を持つ2列のテーブルを追加してください。

1. [TableGenerator](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/tablegenerator/) および [TableOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/tableoptions/). を作成し、入力および出力のPDFパスを追加してください。
2. optionsに対してAddTableメソッドを呼び出し、その後、[TableBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/tablebuilder/)および[TableRowBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/tablerowbuilder/)を使用して、各2つのセルを持つ2行を作成してください。
3. 各セルにテキストフラグメントを追加するには [TableCellBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/tablecellbuilder/) を使用し、その後、Process メソッドを呼び出して PDF を保存してください。

```cpp
#include <Aspose.PDF.Cpp/LowCode/PdfGenerator/TableGenerator.h>
#include <Aspose.PDF.Cpp/LowCode/PdfGenerator/TableOptions.h>
#include <Aspose.PDF.Cpp/LowCode/PdfGenerator/Builder/TableRowBuilder.h>
#include <Aspose.PDF.Cpp/LowCode/PdfGenerator/Builder/TableCellBuilder.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>
#include <Aspose.PDF.Cpp/Generator/BaseParagraph.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <system/array.h>
namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void AddTableToPdf(String inputFile, String outputFile)
    {
        auto processor = MakeObject<TableGenerator>();
        auto options = MakeObject<TableOptions>();
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));

        auto table = options->AddTable();
        auto header = table->AddRow();
        header->AddCell()->AddParagraph(MakeArray<SharedPtr<Aspose::Pdf::BaseParagraph>>({
            MakeObject<Aspose::Pdf::Text::TextFragment>(u"Document") }));
        header->AddCell()->AddParagraph(MakeArray<SharedPtr<Aspose::Pdf::BaseParagraph>>({
            MakeObject<Aspose::Pdf::Text::TextFragment>(u"Status") }));

        auto row = table->AddRow();
        row->AddCell()->AddParagraph(MakeArray<SharedPtr<Aspose::Pdf::BaseParagraph>>({
            MakeObject<Aspose::Pdf::Text::TextFragment>(u"Annual report") }));
        row->AddCell()->AddParagraph(MakeArray<SharedPtr<Aspose::Pdf::BaseParagraph>>({
            MakeObject<Aspose::Pdf::Text::TextFragment>(u"Approved") }));
        processor->Process(options);
    }
}
```

## 2つのPDFドキュメントの結合

2つのPDFを1つのファイルに結合します。最初の入力のページが、2番目の入力のページより前に表示されます。

1. [Merger](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/merger/) と [MergeOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/mergeoptions/). を作成してください。
2. ページの表示順に従って、両方の入力PDFパスを追加してください。
3. 出力PDFのパスを追加し、`Process()`を呼び出してマージされたファイルを書き込んでください。

```cpp
#include <Aspose.PDF.Cpp/LowCode/Merger/Merger.h>
#include <Aspose.PDF.Cpp/LowCode/Merger/MergeOptions.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void MergePdfDocuments(String firstInputFile, String secondInputFile, String outputFile)
    {
        auto processor = MakeObject<Merger>();
        auto options = MakeObject<MergeOptions>();
        // Input order determines the page order in the merged document.
        options->AddInput(MakeObject<FileDataSource>(firstInputFile));
        options->AddInput(MakeObject<FileDataSource>(secondInputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

完全なAPIについては、[Aspose.PDF for C++ API Reference](https://reference.aspose.com/pdf/cpp/) を参照してください。
