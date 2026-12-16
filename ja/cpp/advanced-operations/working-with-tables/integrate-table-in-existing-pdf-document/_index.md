---
title: C++ で CSV から PDF テーブルを作成する
linktitle: テーブルをデータソースと統合する
type: docs
weight: 30
url: /ja/cpp/integrate-table/
description: C++ で選択した CSV 列を読み取り、テーブルを PDF に書き込む
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で CSV データを PDF テーブルにインポートする
Abstract: コンマ区切りのレコードを読み取り、そのヘッダーを選択されたテーブル列にマッピングします。ヘッダーとデータ行を最大 20 行まで新しい PDF に書き込みます。
---

## CSV データから PDF テーブルの作成

CSVインポートは、4つのフィールド（都市、国、人口、およびISO3）を、 shadingされた見出し行と最大20のデータ行を持つ PDF テーブルにマッピングします。

1. CSVの行を読み込んで行に変換し、4つの必須見出し名を特定します。
2. 外枠線と各セルの下線を持つ [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) を作成してください。
3. 選択された列の順序で見出し行と最大20のデータ行をコピーします。不足している値は空文字列として使用し、見出しセルを shade（グレーアウト）します。
4. 新しい [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) のページにテーブルを追加し、 PDF を保存してください。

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

## 関連するテーブルトピック

- [テーブルの操作](/pdf/ja/cpp/working-with-tables/)
- [テーブルの追加](/pdf/ja/cpp/add-table-in-existing-pdf-document/)
- [テーブルの抽出](/pdf/ja/cpp/extract-table-from-existing-pdf-document/)
- [テーブルの操作](/pdf/ja/cpp/manipulate-tables-in-existing-pdf/)
- [テーブルの削除](/pdf/ja/cpp/remove-tables-from-existing-pdf/)
