---
title: "在 C++ 中为 PDF 添加 Bates 编号"
linktitle: "添加页码"
type: docs
weight: 10
url: /zh/cpp/add-bates-numbering/
description: "使用 Aspose.PDF for C++ 通过直接或分页 API 应用六位数的 Bates 编号。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中为 PDF 页面应用顺序 Bates 标识符"
Abstract: "配置共享的 BatesNArtifact 并使用 AddBatesNumbering 或 AddPagination 应用它。两个提供的 C++ 示例在对所有文档页面编号之前均追加两页空白页。"
---

Bates 编号为页面分配顺序标识符。两个 C++ 添加示例均在对整个页面集合编号之前向输入文档追加两页空白页。此行为与 Python 示例不同，Python 示例直接对现有页面进行编号。

共享辅助工具设置从 `000001` 开始的六位数字，无前缀或后缀，右下角放置。将其保存为 `bates-artifact.h`，并置于任一加法示例旁边。配置 SDK 并选择可写入的输出路径。

## 配置共享 Bates 标记

将以下辅助工具保存为 bates-artifact.h，置于加法示例旁边。它配置从 1 开始的六位数字，应用于文档所有页面直至末尾，无前缀或后缀，右下角对齐，并明确设置边距。

1. 创建一个 [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/)。
1. 使用 [PaginationArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/paginationartifact/) 属性设置其页面范围和子集。
1. 在 [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/) 上设置数字位数、起始数字、前缀和后缀。
1. 通过 [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) 属性配置对齐方式和边距。

```cpp
#pragma once
#include <Aspose.PDF.Cpp/Artifacts/BatesNArtifact.h>
#include <Aspose.PDF.Cpp/Artifacts/Pagination/Subset.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>

inline System::SharedPtr<Aspose::Pdf::BatesNArtifact> CreateBatesArtifact()
{
    using namespace Aspose::Pdf;
    auto artifact = System::MakeObject<BatesNArtifact>();
    artifact->set_StartPage(1);
    artifact->set_EndPage(0);
    artifact->set_Subset(Subset::All);
    artifact->set_NumberOfDigits(6);
    artifact->set_StartNumber(1);
    artifact->set_Prefix(u"");
    artifact->set_Suffix(u"");
    artifact->set_ArtifactVerticalAlignment(VerticalAlignment::Bottom);
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Right);
    artifact->set_RightMargin(72);
    artifact->set_LeftMargin(72);
    artifact->set_TopMargin(36);
    artifact->set_BottomMargin(36);
    return artifact;
}
```

## 直接添加 Bates 编号

在文档页面末尾附加两页空白页，并将共享的 Bates 文档属性应用到这些页面。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 在文档末尾附加两页，内容为 [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/)。
1. 调用 CreateBatesArtifact() 方法以获取已配置的 [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/)。
1. 使用 [PageCollectionExtensions::AddBatesNumbering()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollectionextensions/addbatesnumbering/) 将其应用。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include "bates-artifact.h"
#include <Aspose.PDF.Cpp/Artifacts/Pagination/PageCollectionExtensions.h>

void AddBatesNArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 0; i < 2; ++i) {
        document->get_Pages()->Add();
    }
    auto artifact = CreateBatesArtifact();
    PageCollectionExtensions::AddBatesNumbering(document->get_Pages(), artifact);
    document->Save(outputFile);
}
```

## 通过分页添加 Bates 编号

使用相同的辅助函数，但将 Bates 文档作为 PaginationArtifact 对象的集合传递给 AddPagination()。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 在文档末尾附加两页，内容为 [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/)。
1. 调用 CreateBatesArtifact()，并将结果添加到 [PaginationArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/paginationartifact/) 对象的列表中。
1. 调用 [PageCollectionExtensions::AddPagination()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollectionextensions/addpagination/) 以处理文档页面集合。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include "bates-artifact.h"
#include <Aspose.PDF.Cpp/Artifacts/Pagination/PageCollectionExtensions.h>
#include <Aspose.PDF.Cpp/Artifacts/PaginationArtifact.h>
#include <system/collections/list.h>

void AddBatesNArtifactPagination(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 0; i < 2; ++i) {
        document->get_Pages()->Add();
    }
    auto artifact = CreateBatesArtifact();
    auto artifacts = MakeObject<System::Collections::Generic::List<SharedPtr<PaginationArtifact>>>();
    artifacts->Add(artifact);
    PageCollectionExtensions::AddPagination(document->get_Pages(), artifacts);
    document->Save(outputFile);
}
```

## 移动了检查和移除指南

<a id="delete-bates-numbering"></a>

有关此操作，请参见 [删除 Bates 编号](/pdf/zh/cpp/remove-bates-numbering/)。

## 相关工件主题

- [删除 Bates 编号](/pdf/zh/cpp/remove-bates-numbering/)
- [操作 PDF 工件](/pdf/zh/cpp/artifacts/)
