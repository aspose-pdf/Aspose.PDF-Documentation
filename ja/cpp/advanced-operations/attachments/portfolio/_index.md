---
title: "C++ での PDF ポートフォリオの作成と管理"
linktitle: "PDF ポートフォリオの作成と管理"
type: docs
weight: 20
url: /ja/cpp/portfolio/
description: "Excel、Word、PNG ファイルから PDF ポートフォリオを作成するか、C++ で既存のポートフォリオからすべてのファイルを削除します。"
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++ での PDF ポートフォリオへのファイルの追加"
Abstract: "コレクションを作成し、各ソースファイルに対して説明付きのファイル仕様を追加します。既存のポートフォリオからすべてのファイルを削除し、結果を保存する方法を学びます。"
---

PDF ポートフォリオは、関連するファイルを単一の PDF にまとめ、元の形式を保持します。[Aspose.PDF for C++](https://reference.aspose.com/pdf/cpp/) を使用してポートフォリオを作成するか、その内容を削除できます。

## PDF ポートフォリオの作成

この例を実行する前に、`sample_excel.xlsx`、`sample_word.docx`、`sample_image.png` を `inputDir` に配置してください。

1. 空の [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成してください。
1. [Collection](https://reference.aspose.com/pdf/cpp/aspose.pdf/collection/) を作成し、[set_Collection()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/set_collection/) を使用してドキュメントに割り当ててください。
1. 各ファイル名について、[Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) を使用して `inputDir` にパスを構築し、そのパスから [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) を作成してください。
1. [set_Description()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/set_description/) を使用して対応する説明を設定してください。
1. [get_Collection()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_collection/) を使用してポートフォリオを取得し、ファイル仕様を追加するために [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/add/) を呼び出してください。
1. 3 つのファイルをすべて追加したら、[Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) でポートフォリオを `outputFile` に保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Collection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void CreatePortfolio(String inputDir, String outputFile)
{
    auto document = MakeObject<Document>();
    document->set_Collection(MakeObject<Collection>());
    const char16_t* names[] = {u"sample_excel.xlsx", u"sample_word.docx", u"sample_image.png"};
    const char16_t* descriptions[] = {u"Excel File", u"Word File", u"Image File"};
    for (int index = 0; index < 3; ++index) {
        auto file = MakeObject<FileSpecification>(System::IO::Path::Combine(inputDir, names[index]));
        file->set_Description(descriptions[index]);
        document->get_Collection()->Add(file);
    }
    document->Save(outputFile);
}
```

## PDF ポートフォリオ内の全ファイルの削除

前の例で作成したポートフォリオまたは別の PDF ポートフォリオのパスを `inputFile` に指定してください。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を使用してポートフォリオを開いてください。
1. ポートフォリオの [Collection](https://reference.aspose.com/pdf/cpp/aspose.pdf/collection/) を取得するために [get_Collection()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_collection/) を呼び出してください。
1. [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/delete/) を引数なしで呼び出して、ポートフォリオからすべてのファイルを削除してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) を使用して、更新した PDF を `outputFile` に保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Collection.h>

void RemovePortfolioFiles(System::String inputFile, System::String outputFile)
{
    auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
    document->get_Collection()->Delete();
    document->Save(outputFile);
}
```

## 添付ファイルに関するトピック

- [PDF の添付ファイルの操作](/pdf/ja/cpp/attachments/)
- [PDF への添付ファイルの追加](/pdf/ja/cpp/add-attachment-to-pdf-document/)
- [PDF からの添付ファイルの抽出](/pdf/ja/cpp/extract-attachment/)
- [PDF からの添付ファイルの削除](/pdf/ja/cpp/removing-attachment-from-an-existing-pdf/)
