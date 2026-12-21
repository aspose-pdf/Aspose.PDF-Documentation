---
title: "C++ での PDF への添付ファイルの追加"
linktitle: "PDF への添付ファイルの追加"
type: docs
weight: 10
url: /ja/cpp/add-attachment-to-pdf-document/
description: "Aspose.PDF for C++ を使用して既存の PDF に Word 文書を埋め込み、ファイル名をコレクションキーとして使用します。"
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++ での PDF への Word 文書の添付"
Abstract: "パスと説明を含むファイル仕様を作成します。それを埋め込みファイルコレクションに追加し、更新された PDF を保存します。"
---

PDF にファイルを添付するには、文書の埋め込みファイルコレクションにファイルを追加します。`inputFile` に元の PDF のパスを、`outputFile` に新しい PDF のパスを指定してください。

次の例では、既存の PDF に `sample_word.docx` を添付します。Word 文書を入力 PDF と同じディレクトリに配置してください。

1. `inputFile` を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) で開いてください。
1. [Path::GetDirectoryName()](https://reference.aspose.com/pdf/cpp/system.io/path/getdirectoryname/) を使用して、入力 PDF のディレクトリを確認してください。[Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) で `sample_word.docx` を追加してください。
1. Word ドキュメントのパスと説明を含む [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) を作成してください。
1. [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) を使用して [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) を取得してください。[Path::GetFileName()](https://reference.aspose.com/pdf/cpp/system.io/path/getfilename/) が返す名前をキー、ファイル仕様を値として、[Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/add/) を呼び出してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) を使用して、更新した PDF を `outputFile` に保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void Add(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto attachment = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample_word.docx");
    auto file = MakeObject<FileSpecification>(attachment, u"Sample text file");
    document->get_EmbeddedFiles()->Add(System::IO::Path::GetFileName(attachment), file);
    document->Save(outputFile);
}
```

## 添付ファイルに関するトピック

- [PDF の添付ファイルの操作](/pdf/ja/cpp/attachments/)
- [PDF からの添付ファイルの抽出](/pdf/ja/cpp/extract-attachment/)
- [PDF からの添付ファイルの削除](/pdf/ja/cpp/removing-attachment-from-an-existing-pdf/)
- [PDF ポートフォリオの作成と管理](/pdf/ja/cpp/portfolio/)
