---
title: PDF からテーブルを抽出する（C++）
linktitle: テーブルの抽出
type: docs
weight: 20
url: /ja/cpp/extract-table-from-existing-pdf-document/
description: 既存の PDF（C++）からテーブルの行、セル、およびテキストセグメントを読み込む
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: PDF のテーブルコンテンツを TableAbsorber（C++）で読み込む
Abstract: TableAbsorber を使用して、各 PDF ページのテーブルをスキャンし、検出された各セルのテキストセグメントを読み込んで、行をコンソールに出力する
---

## すべてのページからテーブルの抽出

既存の PDF の全ページをスキャンすると、検出されたテーブルのテキストが得られ、そのコードは1行につき1行ずつコンソールに出力します。

1. 入力 PDF を [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開き、そのページを順に処理します。
2. 各ページに対して新しい[`TableAbsorber`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/)を作成し、[`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/).を呼び出してください。
3. [`AbsorbedTable`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedtable/)の行および[`AbsorbedCell`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedcell/)オブジェクトを走査します。各セルのテキストセグメントを出力し、各行の末尾に改行を挿入します。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedCell.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedRow.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/TextSegmentCollection.h>
#include <system/collections/list.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void Extract(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto page : document->get_Pages())
    {
        auto absorber = MakeObject<TableAbsorber>();
        absorber->Visit(page);
        for (auto table : absorber->get_TableList())
        {
            std::cout << "Table ----" << std::endl;
            for (auto row : table->get_RowList())
            {
                for (auto cell : row->get_CellList())
                {
                    std::cout << " | ";
                    for (auto fragment : cell->get_TextFragments())
                        for (auto segment : fragment->get_Segments())
                            std::cout << segment->get_Text();
                }
                std::cout << std::endl;
            }
        }
    }
}
```

## 関連するテーブルトピック

- [テーブルの操作](/pdf/ja/cpp/working-with-tables/)
- [テーブルの追加](/pdf/ja/cpp/add-table-in-existing-pdf-document/)
- [テーブルとデータソースの統合](/pdf/ja/cpp/integrate-table/)
- [テーブルの操作](/pdf/ja/cpp/manipulate-tables-in-existing-pdf/)
- [テーブルの削除](/pdf/ja/cpp/remove-tables-from-existing-pdf/)
