---
title: 在 C++ 中更新现有 PDF 文档中的表格
linktitle: 操作表格
type: docs
weight: 40
url: /zh/cpp/manipulate-tables-in-existing-pdf/
description: 在 C++ 中更改单元格文本或替换 PDF 第一页检测到的表格。
lastmod: "2026-12-03"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中编辑 PDF 表格文本并替换表格
Abstract: 使用 TableAbsorber 在 PDF 页面上识别表格。更新单元格片段或将检测到的表格替换为新构建的表格。
aliases:
    - "/zh/cpp/manipulating-tables/"
---

## 替换表格单元格中的文本

要更新单个单元格，代码会更改第 1 页检测到的第一个表格左上角单元格中的第二个文本片段，然后保存 PDF。

1. 将输入 PDF 作为 [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开，并选择第 1 页。
2. 调用 [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) 来查找该页上的表格。
3. 选择第一个表格、它的第一行以及它的第一个 [`AbsorbedCell`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedcell/)。
4. 将第二个 [`TextFragment`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) 的文本设置为 `New Value`。示例要求该单元格中至少有两个文本片段。
5. 将 [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 保存到输出 PDF。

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

## 替换现有表格

一个新建的两行三列表格取代了第 1 页检测到的第一个表格。

1. 将输入的 PDF 打开为一个 [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并选择第 1 页。
2. 调用 [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) 来查找该页上的表格。
3. 创建一个新的 [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/)，包含两行三列，并使用默认单元格边框。
4. 调用 [`TableAbsorber::Replace()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/replace/) 替换检测到的第一个表格，然后保存 PDF。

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

## 相关的表格主题

- [使用表格 ](/pdf/zh/cpp/working-with-tables/)
- [添加表格 ](/pdf/zh/cpp/add-table-in-existing-pdf-document/)
- [提取表格 ](/pdf/zh/cpp/extract-table-from-existing-pdf-document/)
- [将表格与数据源集成 ](/pdf/zh/cpp/integrate-table/)
- [删除表格 ](/pdf/zh/cpp/remove-tables-from-existing-pdf/)
