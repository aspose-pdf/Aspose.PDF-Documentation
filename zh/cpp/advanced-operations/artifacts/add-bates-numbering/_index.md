---
title: 在 C++ 中向 PDF 添加 Bates 编号
linktitle: 添加 Bates 编号
type: docs
weight: 10
url: /zh/cpp/add-bates-numbering/
description: 使用 Aspose.PDF for C++ 通过直接或分页 API 应用六位数 Bates 编号。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中对 PDF 页面应用顺序 Bates 标识符
Abstract: 配置共享的 BatesNArtifact 并使用 AddBatesNumbering 或 AddPagination 应用它。提供的两个 C++ 示例在对所有文档页面编号之前会在前面添加两页空白页。
---

Bates 编号为页面分配顺序标识符。两个 C++ 添加示例在对整个页面集合进行编号之前，会在输入文档前添加两页空白页。这种行为不同于 Python 示例，后者对已有页面进行编号。

共享助手将数字设为六位数，起始于 `000001`，不使用前缀或后缀，放置在右下角。将其保存为 `bates-artifact.h`，放置在任一添加示例旁边。配置 SDK 并选择一个可写的输出路径。

## 配置共享的 Bates artifact

将以下助手保存为 bates-artifact.h，放在 addition 示例旁边。它配置六位数字，起始为 1，覆盖文档结束的所有页，未设置前缀或后缀，右下角对齐，并使用显式边距。

1. 创建一个 [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/)。
1. 使用 [PaginationArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/paginationartifact/) 属性设置其页范围和子集。
1. 在 [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/) 上设置位数、起始编号、前缀和后缀。
1. 通过 [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) 属性配置对齐和边距。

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

附加两页空白页并将共享的 Bates 工件应用于文档页面。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 使用 [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) 追加两页。
1. 调用 CreateBatesArtifact() 获取已配置的 [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/)。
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

使用相同的帮助器，但将 Bates 工件作为 PaginationArtifact 对象的集合传递给 AddPagination()。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 使用 [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) 追加两页。
1. 调用 CreateBatesArtifact() 并将结果添加到 [PaginationArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/paginationartifact/) 对象的列表中。
1. 对文档页面集合调用 [PageCollectionExtensions::AddPagination()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollectionextensions/addpagination/)。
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

## 已移动检查和删除指南

<a id="delete-bates-numbering"></a>

请参阅 [删除 Bates 编号](/pdf/zh/cpp/remove-bates-numbering/) 来执行此操作。

## 相关工件主题

- [删除 Bates 编号](/pdf/zh/cpp/remove-bates-numbering/)
- [处理 PDF 工件](/pdf/zh/cpp/artifacts/)
