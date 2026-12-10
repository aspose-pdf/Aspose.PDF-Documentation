---
title: 在 C++ 中从现有 PDF 文档中删除表格
linktitle: 删除表格
type: docs
weight: 50
url: /zh/cpp/remove-tables-from-existing-pdf/
description: 从选定的 PDF 页面中删除首个检测到的表格或全部检测到的表格，使用 C++。
lastmod: "2026-12-03"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 TableAbsorber 在 C++ 中删除检测到的 PDF 表格
Abstract: 在选定的 PDF 页面上查找表格并删除一个或全部检测到的表格。这两个示例均处理第一页。
aliases:
    - "/zh/cpp/removing-tables/"
---

## 从页面中删除首个表格

在第 1 页检测到表格后，代码删除首个表格并保存修改后的 PDF。

1. 将输入 PDF 打开为 [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并选择第 1 页。
2. 调用 [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) 以查找该页上的表格。
3. 调用 [`TableAbsorber::Remove()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/remove/) 并传入首个检测到的表格，然后保存 PDF。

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

## 从页面中删除所有检测到的表格

要清除第 1 页的检测表格，代码会删除每一个并保存更新后的 PDF。

1. 将输入 PDF 打开为一个 [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并选择第 1 页。
2. 调用 [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) 来查找该页上的表格。
3. 在删除之前，将检测到的 [`AbsorbedTable`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedtable/) 对象复制到向量中。
4. 对每个复制的表格调用 [`TableAbsorber::Remove()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/remove/) 并保存 PDF。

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

## 相关的表格主题

- [使用表格 ](/pdf/zh/cpp/working-with-tables/)
- [添加表格 ](/pdf/zh/cpp/add-table-in-existing-pdf-document/)
- [提取表格 ](/pdf/zh/cpp/extract-table-from-existing-pdf-document/)
- [将表格与数据源集成 ](/pdf/zh/cpp/integrate-table/)
- [操作表格 ](/pdf/zh/cpp/manipulate-tables-in-existing-pdf/)
