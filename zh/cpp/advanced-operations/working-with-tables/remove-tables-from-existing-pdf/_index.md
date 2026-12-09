---
title: "从 C++ 中现有的 PDF 文档中移除表格"
linktitle: "移除表格"
type: docs
weight: 50
url: /zh/cpp/remove-tables-from-existing-pdf/
description: "从 C++ 中选定的 PDF 页中移除检测到的第一个表格或所有检测到的表格。"
lastmod: "2026-12-09"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 C++ 中的 TableAbsorber 删除检测到的 PDF 表格"
Abstract: "在选定的 PDF 页上查找表格并移除一个或所有检测到的表格。两个示例均处理第一页。"
---

## 从页面中移除第一个表格

在检测到第 1 页上的表格后，代码移除第一个表格并保存修改后的 PDF。

1. 将输入的 PDF 作为 [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开，并选择第 1 页。
2. 调用 [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) 在该页上查找表格。
3. 调用 [`TableAbsorber::Remove()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/remove/)，处理首个检测到的表格，并保存 PDF。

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

## 从页面中移除所有检测到的表格

为清空第 1 页的检测到表格，代码会逐一移除每个表格并保存更新后的 PDF。

1. 将输入的 PDF 作为 [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开，并选择第 1 页。
2. 调用 [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) 在该页上查找表格。
3. 在移除表格前，先将检测到的 [`AbsorbedTable`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedtable/) 对象复制到一个向量中。
4. 对每个已复制的表格调用 [`TableAbsorber::Remove()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/remove/)，并保存 PDF。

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

## 相关表格主题

- [表格操作](/pdf/zh/cpp/working-with-tables/)
- [添加表格](/pdf/zh/cpp/add-table-in-existing-pdf-document/)
- [提取表格](/pdf/zh/cpp/extract-table-from-existing-pdf-document/)
- [将表格与数据源集成](/pdf/zh/cpp/integrate-table/)
- [操作表格](/pdf/zh/cpp/manipulate-tables-in-existing-pdf/)
