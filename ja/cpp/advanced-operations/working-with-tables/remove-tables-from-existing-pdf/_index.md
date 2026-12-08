---
title: C++ の既存の PDF ドキュメントからテーブルを削除
linktitle: テーブルの削除
type: docs
weight: 50
url: /ja/cpp/remove-tables-from-existing-pdf/
description: C++ で選択された PDF ページから、検出された最初のテーブルまたはすべての検出されたテーブルを削除します。
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++で TableAbsorber を使用して検出された PDF テーブルを削除
Abstract: 選択した PDF ページ上のテーブルを見つけ、検出されたテーブルの1つまたはすべてを削除します。両方の例は最初のページを処理します。
---

## ページから最初のテーブルの削除

ページ1でテーブルを検出した後、コードは最初のテーブルを削除し、変更された PDF を保存します。

1. PDF を [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開き、ページ1を選択してください。
2. そのページのテーブルを見つけるために [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) を呼び出してください。
3. 最初に検出されたテーブルで [`TableAbsorber::Remove()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/remove/) を呼び出し、PDF を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <system/collections/list.h>
#include <stdexcept>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveOneTable(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);
    if (absorber->get_TableList()->get_Count() == 0)
        throw std::runtime_error("No tables found");
    absorber->Remove(absorber->get_TableList()->idx_get(0));
    document->Save(outputFile);
}
```

## ページから検出されたすべてのテーブルの削除

ページ1の検出されたテーブルをクリアするには、コードがそれぞれのテーブルを削除し、更新された PDF を保存します。

1. 入力 PDF を [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開き、ページ 1 を選択してください。
2. [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) を呼び出して、そのページのテーブルを見つけます。
3. 検出された [`AbsorbedTable`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedtable/) オブジェクトをベクターにコピーしてから、削除してください。
4. コピーされた各テーブルに対して [`TableAbsorber::Remove()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/remove/) を呼び出し、PDF を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <system/collections/list.h>
#include <vector>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveAllTables(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);
    std::vector<SharedPtr<AbsorbedTable>> tables;
    for (auto table : absorber->get_TableList())
        tables.push_back(table);
    for (auto table : tables)
        absorber->Remove(table);
    document->Save(outputFile);
}
```

## 関連テーブルトピック

- [テーブルの操作](/pdf/ja/cpp/working-with-tables/)
- [表の追加](/pdf/ja/cpp/add-table-in-existing-pdf-document/)
- [表の抽出](/pdf/ja/cpp/extract-table-from-existing-pdf-document/)
- [表とデータソースの統合](/pdf/ja/cpp/integrate-table/)
- [表の操作](/pdf/ja/cpp/manipulate-tables-in-existing-pdf/)
