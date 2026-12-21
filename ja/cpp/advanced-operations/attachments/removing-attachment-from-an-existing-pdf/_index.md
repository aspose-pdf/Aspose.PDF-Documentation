---
title: "C++ での PDF からの添付ファイルの削除"
linktitle: "PDF からの添付ファイルの削除"
type: docs
weight: 30
url: /ja/cpp/removing-attachment-from-an-existing-pdf/
description: "コレクションキーで埋め込みファイルを 1 つ削除するか、Aspose.PDF for C++ を使用して PDF からすべての埋め込みファイルを削除します。"
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++ での PDF 内の埋め込みファイルの個別削除と一括削除"
Abstract: "DeleteByKey を使用すると、埋め込みファイルコレクションから指定した項目を削除できます。すべての項目を削除するには、引数なしで Delete を呼び出してから PDF を保存してください。"
---

元の PDF を残すには、`inputFile` に元の PDF のパスを指定し、`outputFile` には別のパスを指定してください。

## キーを指定した添付ファイルの削除

ファイルの追加時に指定したキーを使用してください。このキーは、[FileSpecification::get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/) が返すファイル名と異なる場合があります。

1. `inputFile` を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) で開いてください。
1. ドキュメントの [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) にアクセスするには [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) を呼び出してください。
1. そのキーのエントリを削除するには `rfc822.txt` を [DeleteByKey()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/deletebykey/) に渡してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) を使用して、更新した PDF を `outputFile` に保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>

void RemoveSingle(System::String inputFile, System::String outputFile)
{
    auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
    document->get_EmbeddedFiles()->DeleteByKey(u"rfc822.txt");
    document->Save(outputFile);
}
```

## すべての埋め込みファイルの削除

1. `inputFile` を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) で開いてください。
1. 文書の [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) にアクセスするには [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) を呼び出してください。
1. [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/delete/) を引数なしで呼び出して、コレクション内のすべてのエントリを削除してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) を使用して、更新した PDF を `outputFile` に保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>

void RemoveAll(System::String inputFile, System::String outputFile)
{
    auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
    document->get_EmbeddedFiles()->Delete();
    document->Save(outputFile);
}
```

## 添付ファイルに関するトピック

- [PDF の添付ファイルの操作](/pdf/ja/cpp/attachments/)
- [PDF への添付ファイルの追加](/pdf/ja/cpp/add-attachment-to-pdf-document/)
- [PDF からの添付ファイルの抽出](/pdf/ja/cpp/extract-attachment/)
- [PDF ポートフォリオの作成と管理](/pdf/ja/cpp/portfolio/)
