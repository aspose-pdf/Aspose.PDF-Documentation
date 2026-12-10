---
title: 在 C++ 中从 CSV 创建 PDF 表格
linktitle: 将表格与数据源集成
type: docs
weight: 30
url: /zh/cpp/integrate-table/
description: 读取选定的 CSV 列并在 C++ 中将表格写入 PDF。
lastmod: "2026-12-03"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中将 CSV 数据导入 PDF 表格
Abstract: 读取逗号分隔的记录并将其标题映射到选定的表格列。将标题和最多 20 行数据写入新的 PDF。
---

## 从 CSV 数据创建 PDF 表格

CSV 导入将四个字段（city、country、population 和 ISO3）映射到带有阴影标题且最多包含 20 行数据的 PDF 表格。

1. 将 CSV 行读取为行并定位四个必需的标题名称。
2. 创建一个 [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/)，它具有外部边框和每个单元格的底部边框。
3. 按选定的列顺序复制标题和最多 20 行数据。对缺失的值使用空字符串，并对标题单元格进行着色。
4. 将表格添加到新 [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 的页面中并保存 PDF。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <system/io/file.h>
#include <system/array.h>
#include <vector>
#include <algorithm>
#include <stdexcept>
#include <initializer_list>

using namespace System;
using namespace Aspose::Pdf;

void CreatePdfFromCsv(String inputFile, String outputFile)
{
    std::vector<std::vector<String>> rows;
    for (const auto &line : System::IO::File::ReadAllLines(inputFile))
    {
        std::vector<String> row;
        String value;
        bool quoted = false;
        for (int i = 0; i < line.get_Length(); ++i)
        {
            auto ch = line[i];
            if (ch == u'"')
            {
                if (quoted && i + 1 < line.get_Length() && line[i + 1] == u'"')
                {
                    value += u'"';
                    ++i;
                }
                else
                    quoted = !quoted;
            }
            else if (ch == u',' && !quoted)
            {
                row.push_back(value);
                value = String::Empty;
            }
            else
                value += ch;
        }
        row.push_back(value);
        rows.push_back(row);
    }
    if (rows.empty())
        throw std::runtime_error("CSV file is empty");
    std::vector<size_t> columns;
    for (const auto &name : {u"city", u"country", u"population", u"iso3"})
    {
        auto it = std::find(rows[0].begin(), rows[0].end(), String(name));
        if (it == rows[0].end())
            throw std::runtime_error("Required CSV column is missing");
        columns.push_back(it - rows[0].begin());
    }
    auto document = MakeObject<Document>();
    auto table = MakeObject<Table>();
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1.0f, Color::get_LightGray()));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::Bottom, 1.0f, Color::get_LightGray()));
    for (size_t i = 0; i < std::min<size_t>(21, rows.size()); ++i)
    {
        auto row = table->get_Rows()->Add();
        if (i == 0)
            row->set_IsRowBroken(false);
        for (auto column : columns)
        {
            auto cell = row->get_Cells()->Add(column < rows[i].size() ? rows[i][column] : String::Empty);
            if (i == 0)
                cell->set_BackgroundColor(Color::get_LightGray());
        }
    }
    document->get_Pages()->Add()->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

## 相关表格主题

- [使用表格 ](/pdf/zh/cpp/working-with-tables/)
- [添加表格 ](/pdf/zh/cpp/add-table-in-existing-pdf-document/)
- [提取表格 ](/pdf/zh/cpp/extract-table-from-existing-pdf-document/)
- [操作表格 ](/pdf/zh/cpp/manipulate-tables-in-existing-pdf/)
- [删除表格 ](/pdf/zh/cpp/remove-tables-from-existing-pdf/)
