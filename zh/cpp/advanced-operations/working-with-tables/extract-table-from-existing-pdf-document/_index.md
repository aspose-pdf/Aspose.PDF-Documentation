---
title: "在 C++ 中从 PDF 提取表格"
linktitle: "提取表格"
type: docs
weight: 20
url: /zh/cpp/extract-table-from-existing-pdf-document/
description: "在 C++ 中从现有的 PDF 读取表格行、单元格和文本段落。"
lastmod: "2026-12-09"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中使用 TableAbsorber 读取 PDF 表格内容"
Abstract: "扫描每页 PDF，查找包含 TableAbsorber 的表格。读取每个检测到单元格中的文本片段，并将行打印到控制台。"
---

## 从每页中提取表格

扫描现有 PDF 的每一页，可获取检测到的表格文本，代码将逐行打印至控制台。

1. 以 [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开输入 PDF，并遍历其各页。
2. 为每页创建一个全新的 [`TableAbsorber`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/)，并调用 [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/)。
3. 遍历 [`AbsorbedTable`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedtable/) 行和 [`AbsorbedCell`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedcell/) 对象。打印每个单元格的文本片段，并在每行末尾添加换行符。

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

## 相关表格主题

- [表格操作](/pdf/zh/cpp/working-with-tables/)
- [添加表格](/pdf/zh/cpp/add-table-in-existing-pdf-document/)
- [将表格与数据源集成](/pdf/zh/cpp/integrate-table/)
- [操作表格](/pdf/zh/cpp/manipulate-tables-in-existing-pdf/)
- [移除表格](/pdf/zh/cpp/remove-tables-from-existing-pdf/)
