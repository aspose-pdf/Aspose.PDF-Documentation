---
title: "C++ での PDF からの添付ファイルの抽出"
linktitle: "PDF からの添付ファイルの抽出"
type: docs
weight: 50
url: /ja/cpp/extract-attachment/
description: "C++ で埋め込みファイルを名前で抽出し、メタデータを確認する方法と、PDF のファイル添付注釈からファイルを保存する方法を説明します。"
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++ での PDF 添付ファイルの保存とメタデータの読み取り"
Abstract: "埋め込みファイルコレクションから特定のファイルを検索するか、すべてのファイルをディレクトリに保存します。別の例では、ページ 1 の最初の添付ファイルを取得します。"
---

[EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) を使用して文書の添付ファイルを取得します。ページに添付されたファイルについては、そのページの注釈を読み取ります。

`inputFile` に PDF のパスを指定してください。`outputFile` には書き込み可能なパスを、`outputDir` には既存のディレクトリを指定してください。出力ファイル名が重複すると、先に保存したファイルが上書きされることがあります。

## 名前を指定した添付ファイルの抽出

この例では、名前が `rfc822.txt` と一致する最初の添付ファイルを `outputFile` に保存します。

1. `inputFile` を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) で開いてください。
1. [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) が返すファイル仕様を反復処理してください。
1. 各エントリについて [FileSpecification::get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/) と `rfc822.txt` を比較してください。
1. 名前が最初に一致した時点で、[File::Create()](https://reference.aspose.com/pdf/cpp/system.io/file/create/) を使用して `outputFile` を作成してください。次に、[CopyTo()](https://reference.aspose.com/pdf/cpp/system.io/stream/copyto/) を使用して、[get_Contents()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_contents/) が返すストリームの内容をそのファイルにコピーしてください。
1. 出力ストリームに対して [Close()](https://reference.aspose.com/pdf/cpp/system.io/stream/close/) を呼び出し、関数を終了してください。名前が一致しない場合は `std::runtime_error` をスローしてください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <stdexcept>

using namespace System;
using namespace Aspose::Pdf;

void ExtractSingle(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& file : document->get_EmbeddedFiles()) {
        if (file->get_Name() == u"rfc822.txt") {
            auto output = System::IO::File::Create(outputFile);
            file->get_Contents()->CopyTo(output);
            output->Close();
            return;
        }
    }
    throw std::runtime_error("Attachment 'rfc822.txt' not found in PDF");
}
```

## すべての添付ファイルの抽出とメタデータの表示

次の例では、各埋め込みファイルを `outputDir` に保存し、そのメタデータをコンソールに出力します。

1. `inputFile` を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) で開いてください。
1. [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) を呼び出し、コレクション内の各 [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) を処理してください。
1. [get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/) で名前を読み取ってください。空の場合は [get_UnicodeName()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_unicodename/) を試してください。両方とも空の場合は、`attachment_1.bin` のような名前を生成してください。
1. [get_Description()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_description/) からの説明と [get_MIMEType()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_mimetype/) の MIME タイプとともに、選択された名前を出力してください。
1. [get_Params()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_params/) が [FileParams](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/) オブジェクトを返す場合、作成日、更新日、サイズをそれぞれ [get_CreationDate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/get_creationdate/)、[get_ModDate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/get_moddate/)、[get_Size()](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/get_size/) で出力してください。
1. [Path::GetFileName()](https://reference.aspose.com/pdf/cpp/system.io/path/getfilename/) でディレクトリコンポーネントを除去してください。空の名前、`.`、または `..` を生成された名前に置き換え、次に [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) を使って `outputDir` 内のパスを構築してください。
1. [File::Create()](https://reference.aspose.com/pdf/cpp/system.io/file/create/) で出力ファイルを作成してください。[CopyTo()](https://reference.aspose.com/pdf/cpp/system.io/stream/copyto/) を使用して、[get_Contents()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_contents/) が返すストリームの内容をファイルにコピーしてください。次に、出力ストリームの [Close()](https://reference.aspose.com/pdf/cpp/system.io/stream/close/) を呼び出してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <Aspose.PDF.Cpp/FileParams.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;

void ExtractAll(String inputFile, String outputDir)
{
    auto document = MakeObject<Document>(inputFile);
    int index = 1;
    for (auto& file : document->get_EmbeddedFiles()) {
        auto name = file->get_Name();
        if (String::IsNullOrWhiteSpace(name)) name = file->get_UnicodeName();
        if (String::IsNullOrWhiteSpace(name)) name = String::Format(u"attachment_{0}.bin", index);
        std::cout
            << "Name: " << name << std::endl
            << "Description: " << file->get_Description() << std::endl
            << "Mime Type: " << file->get_MIMEType() << std::endl;
        if (auto params = file->get_Params()) {
            std::cout << "Creation Date: " << params->get_CreationDate()
                << "\nModification Date: " << params->get_ModDate()
                << "\nSize: " << params->get_Size() << std::endl;
        }
        // Keep embedded paths within the selected output directory.
        name = System::IO::Path::GetFileName(name);
        if (name == u"." || name == u".." || String::IsNullOrWhiteSpace(name))
            name = String::Format(u"attachment_{0}.bin", index);
        auto output = System::IO::File::Create(System::IO::Path::Combine(outputDir, name));
        file->get_Contents()->CopyTo(output);
        output->Close();
        ++index;
    }
}
```

## ファイル添付注釈からのファイルの抽出

[FileAttachmentAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/fileattachmentannotation/) は、ファイルを PDF ページ上の位置に関連付けます。ファイルを取得するには、そのページ上の注釈を読み取ります。

この例はページ 1 のみをチェックします。注釈タイプが混在しているページでは、`ExplicitCast` を呼び出す前に注釈タイプを確認してください。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を使用して `inputFile` を開いてください。
1. [get_Pages()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_pages/) でページにアクセスし、[PageCollection::idx_get(1)](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/idx_get/) を使用してページ 1 を選択してください。
1. [Page::get_Annotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) を呼び出し、[AnnotationCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/) を反復処理してください。
1. `ExplicitCast` を使用して注釈を [FileAttachmentAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/fileattachmentannotation/) にキャストしてください。結果が null の場合は、次の注釈に進んでください。
1. [get_File()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/fileattachmentannotation/get_file/) を呼び出して [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) を取得してください。[get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/) からベース名を [Path::GetFileName()](https://reference.aspose.com/pdf/cpp/system.io/path/getfilename/) で抽出してください。
1. `extracted-` を名前のプレフィックスとして付け、[Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) を使用して `outputDir` 内のパスを構築してください。
1. [File::Create()](https://reference.aspose.com/pdf/cpp/system.io/file/create/) で出力ファイルを作成してください。[CopyTo()](https://reference.aspose.com/pdf/cpp/system.io/stream/copyto/) を使用して、[get_Contents()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_contents/) が返すストリームの内容をファイルにコピーしてください。次に、出力ストリームの [Close()](https://reference.aspose.com/pdf/cpp/system.io/stream/close/) を呼び出してください。
1. 最初のファイルを保存したら関数を終了してください。ループがファイルを保存せずに終了した場合は、メッセージを出力してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/FileAttachmentAnnotation.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void ExtractAnnotation(String inputFile, String outputDir)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        auto attachment = ExplicitCast<FileAttachmentAnnotation>(annotation);
        if (!attachment) continue;
        auto file = attachment->get_File();
        auto name = u"extracted-" + System::IO::Path::GetFileName(file->get_Name());
        auto output = System::IO::File::Create(System::IO::Path::Combine(outputDir, name));
        file->get_Contents()->CopyTo(output);
        output->Close();
        return;
    }
    std::cout << "File attachment annotation not found." << std::endl;
}
```

## 添付ファイルに関するトピック

- [PDF の添付ファイルの操作](/pdf/ja/cpp/attachments/)
- [PDF への添付ファイルの追加](/pdf/ja/cpp/add-attachment-to-pdf-document/)
- [PDF からの添付ファイルの削除](/pdf/ja/cpp/removing-attachment-from-an-existing-pdf/)
- [PDF ポートフォリオの作成と管理](/pdf/ja/cpp/portfolio/)
