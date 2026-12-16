---
title: C++ の既存 PDF ドキュメントのテーブルを更新する
linktitle: テーブルの操作
type: docs
weight: 40
url: /ja/cpp/manipulate-tables-in-existing-pdf/
description: C++ の PDF の最初のページで、セルのテキストを変更するか、検出されたテーブルを置き換える。
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で PDF テーブルテキストを編集し、テーブルを置き換える
Abstract: TableAbsorber を使用して PDF ページ上のテーブルを識別する。セルのフラグメントを更新するか、検出されたテーブルを新しく構築したテーブルに置き換える。
---

## テーブルセルのテキストを置き換える

1 页上检测到的第一个表格的左上角单元格中，代码会更改第二个文本片段，并保存 PDF。

1. 以 [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开输入的 PDF，并选择第 1 页。
2. 调用 [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) 以查找该页上的表格。
3. 选择第一个表格、其第一行及该行的第一 [`AbsorbedCell`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedcell/).。
4. 将第二 [`TextFragment`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) 的文本设置为 `New Value`。该示例要求该单元格中至少包含两个文本片段。
5. 将 [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 保存至输出的 PDF。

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
#include <system/collections/list.h>
#include <stdexcept>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceCells(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);
    if (absorber->get_TableList()->get_Count() == 0)
        throw std::runtime_error("No tables found");
    auto rows = absorber->get_TableList()->idx_get(0)->get_RowList();
    if (rows->get_Count() == 0)
        throw std::runtime_error("The target table has no rows");
    auto cells = rows->idx_get(0)->get_CellList();
    if (cells->get_Count() == 0)
        throw std::runtime_error("The target row has no cells");
    auto fragments = cells->idx_get(0)->get_TextFragments();
    if (fragments->get_Count() == 0)
        throw std::runtime_error("The target cell has no text fragments");
    fragments->idx_get(1)->set_Text(u"New Value");
    document->Save(outputFile);
}
```

## 既存のテーブルを置き換える

ページ 1 で検出された最初のテーブルの代わりに、新しい2行3列のテーブルが配置されます。

1. 入力 PDF を [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開き、ページ 1 を選択してください。
2. ページ上のテーブルを検出するには [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) を呼び出してください。
3. 2行3列で、デフォルトのセル境界線を持つ新しい [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) を作成してください。
4. 検出された最初のテーブルを [`TableAbsorber::Replace()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/replace/) で置き換え、PDF を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <system/collections/list.h>
#include <stdexcept>
#include <initializer_list>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTable(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);
    if (absorber->get_TableList()->get_Count() == 0)
        throw std::runtime_error("No tables found");
    auto table = MakeObject<Table>();
    table->set_ColumnWidths(u"100 100 100");
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 1.0f));
    auto row = table->get_Rows()->Add();
    for (const auto &text : {u"Col 1", u"Col 2", u"Col 3"})
        row->get_Cells()->Add(text);
    row = table->get_Rows()->Add();
    for (const auto &text : {u"Col 12", u"Col 22", u"Col 32"})
        row->get_Cells()->Add(text);
    absorber->Replace(page, absorber->get_TableList()->idx_get(0), table);
    document->Save(outputFile);
}
```

## 関連するテーブル話題

- [テーブルの操作](/pdf/ja/cpp/working-with-tables/)
- [テーブルの追加](/pdf/ja/cpp/add-table-in-existing-pdf-document/)
- [テーブルの抽出](/pdf/ja/cpp/extract-table-from-existing-pdf-document/)
- [データソースとのテーブル統合](/pdf/ja/cpp/integrate-table/)
- [テーブルの削除](/pdf/ja/cpp/remove-tables-from-existing-pdf/)
