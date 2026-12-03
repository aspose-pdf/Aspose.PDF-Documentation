---
title: 在 C++ 中拆分 PDF 文档
linktitle: 拆分 PDF 文档
type: docs
weight: 60
url: /zh/cpp/split-pdf-document/
description: 使用 Aspose.PDF for C++ 将 PDF 文档拆分为单独的页面、均衡的部分、页码范围、自定义分组或奇数页和偶数页。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中将 PDF 页面拆分为范围和自定义分组
Abstract: 学习如何使用 Aspose.PDF for C++ 将 PDF 文档拆分为单独的页面、均衡的部分或选定的范围。示例还创建自定义页面组并将奇数页和偶数页分离。
---

使用 Aspose.PDF for C++ 将 PDF 文档拆分为单页、均衡部分、页面范围、自定义分组或奇偶页面，适用于 C++。

## 拆分为单独的页面

1. 创建输出目录。
1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 遍历从 1 开始的页码。
1. 为每页创建一个输出 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)，并使用 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) 进行复制。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 将每个部分保存为 Page_N.pdf。

```cpp
#include <system/io/path.h>
#include <filesystem>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocuments(String inputFile, String outputDir)
{
    std::filesystem::create_directories(std::filesystem::path(outputDir.ToWCS()));
    auto document = MakeObject<Document>(inputFile);
    const int totalPages = document->get_Pages()->get_Count();
    for (int pageNumber = 1; pageNumber <= totalPages; ++pageNumber) {
        auto part = MakeObject<Document>();
        part->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageNumber));
        part->Save(System::IO::Path::Combine(outputDir, String::Format(u"Page_{0}.pdf", pageNumber)));
    }
}
```

## 拆分为两部分

1. 创建输出目录。
1. 打开输入 PDF 作为一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 计算中点，对于页数为奇数的情况，将额外的一页分配给第一部分。
1. 将每个非空范围复制到一个新的 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 中，使用 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存每个部分。

```cpp
#include <system/io/path.h>
#include <filesystem>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocumentsIntoTwoParts(String inputFile, String outputDir)
{
    std::filesystem::create_directories(std::filesystem::path(outputDir.ToWCS()));
    auto document = MakeObject<Document>(inputFile);
    const int totalPages = document->get_Pages()->get_Count();
    const int midPoint = totalPages / 2 + totalPages % 2;
    for (int partIndex = 1; partIndex <= 2; ++partIndex) {
        auto part = MakeObject<Document>();
        const int startPage = partIndex == 1 ? 1 : midPoint + 1;
        const int endPage = partIndex == 1 ? midPoint : totalPages;
        if (startPage > endPage) {
            continue;
        }
        for (int pageNumber = startPage; pageNumber <= endPage; ++pageNumber) {
            part->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageNumber));
        }
        part->Save(System::IO::Path::Combine(outputDir, String::Format(u"Part_{0}.pdf", partIndex)));
    }
}
```

## 每 N 页拆分

1. 要求 pagesPerPart 为正值并创建输出目录。
1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 计算每个最多 N 页的连续范围。
1. 使用 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) 将每个范围复制到一个新的 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 中。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存每个部分。

```cpp
#include <system/io/path.h>
#include <filesystem>
#include <system/math.h>
#include <system/exceptions.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocumentsEveryNPages(String inputFile, String outputDir, int pagesPerPart)
{
    if (pagesPerPart <= 0) {
        throw ArgumentOutOfRangeException(u"pagesPerPart", u"Pages per part must be positive.");
    }
    std::filesystem::create_directories(std::filesystem::path(outputDir.ToWCS()));
    auto document = MakeObject<Document>(inputFile);
    const int totalPages = document->get_Pages()->get_Count();
    int partIndex = 1;
    for (int startPage = 1; startPage <= totalPages;) {
        const int count = Math::Min(pagesPerPart, totalPages - startPage + 1);
        const int endPage = startPage + count - 1;
        auto part = MakeObject<Document>();
        for (int pageNumber = startPage; pageNumber <= endPage; ++pageNumber) {
            part->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageNumber));
        }
        part->Save(System::IO::Path::Combine(outputDir,
            String::Format(u"Every_{0}_Part_{1}.pdf", pagesPerPart, partIndex++)));
        if (endPage == totalPages) {
            break;
        }
        startPage = endPage + 1;
    }
}
```

## 按页范围拆分

1. 创建输出目录。
1. 将输入的 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用提供的范围 1–3、4–6，以及 7 到最后一页。
1. 将范围结束裁剪到页数并跳过空范围。
1. 使用 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) 复制每个范围，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 将其保存。

```cpp
#include <system/io/path.h>
#include <filesystem>
#include <system/math.h>
#include <array>
#include <utility>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocumentsByPageRanges(String inputFile, String outputDir)
{
    std::filesystem::create_directories(std::filesystem::path(outputDir.ToWCS()));
    auto document = MakeObject<Document>(inputFile);
    const int totalPages = document->get_Pages()->get_Count();
    const std::array<std::pair<int, int>, 3> ranges = {{{1, 3}, {4, 6}, {7, totalPages}}};
    for (std::size_t index = 0; index < ranges.size(); ++index) {
        const int startPage = ranges[index].first;
        const int endPage = Math::Min(ranges[index].second, totalPages);
        if (startPage > endPage) {
            continue;
        }
        auto part = MakeObject<Document>();
        for (int pageNumber = startPage; pageNumber <= endPage; ++pageNumber) {
            part->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageNumber));
        }
        part->Save(System::IO::Path::Combine(outputDir,
            String::Format(u"Range_{0}_{1}_to_{2}.pdf", static_cast<int>(index + 1), startPage, endPage)));
    }
}
```

## 分离第一页

1. 创建输出目录。
1. 打开输入 PDF 作为一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 当没有页面时返回。
1. 将第 1 页复制到一个新的 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 中，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).保存。
1. 使用 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) 复制第 2 页至末页，并在存在时保存它们。

```cpp
#include <system/io/path.h>
#include <filesystem>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocumentsFirstPageAndRest(String inputFile, String outputDir)
{
    std::filesystem::create_directories(std::filesystem::path(outputDir.ToWCS()));
    auto document = MakeObject<Document>(inputFile);
    const int totalPages = document->get_Pages()->get_Count();
    if (totalPages == 0) {
        return;
    }
    auto firstPage = MakeObject<Document>();
    firstPage->get_Pages()->CopyPage(document->get_Pages()->idx_get(1));
    firstPage->Save(System::IO::Path::Combine(outputDir, u"First_Page.pdf"));
    if (totalPages == 1) {
        return;
    }
    auto remainingPages = MakeObject<Document>();
    for (int pageNumber = 2; pageNumber <= totalPages; ++pageNumber) {
        remainingPages->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageNumber));
    }
    remainingPages->Save(System::IO::Path::Combine(outputDir, u"Remaining_Pages.pdf"));
}
```

## 分离最后一页

1. 创建输出目录。
1. 将输入的 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 当没有页面时返回。
1. 将最后一页复制到一个新的 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 中，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存。
1. 删除原始 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) 的最后一页，并在存在的情况下保存前面的页面。

```cpp
#include <system/io/path.h>
#include <filesystem>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocumentsLastPageAndRest(String inputFile, String outputDir)
{
    std::filesystem::create_directories(std::filesystem::path(outputDir.ToWCS()));
    auto document = MakeObject<Document>(inputFile);
    const int totalPages = document->get_Pages()->get_Count();
    if (totalPages == 0) {
        return;
    }
    auto lastPage = MakeObject<Document>();
    lastPage->get_Pages()->CopyPage(document->get_Pages()->idx_get(totalPages));
    lastPage->Save(System::IO::Path::Combine(outputDir, u"Last_Page.pdf"));
    if (totalPages == 1) {
        return;
    }
    document->get_Pages()->Delete(totalPages);
    document->Save(System::IO::Path::Combine(outputDir, u"Previous_Pages.pdf"));
}
```

## 拆分为三个平衡的部分

1. 创建输出目录。
1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 最多使用三个非空部分。
1. 将剩余页面分配到前面的部分。
1. 使用 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) 复制每个连续范围，并使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存它。

```cpp
#include <system/io/path.h>
#include <filesystem>
#include <system/math.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocumentsIntoThreeParts(String inputFile, String outputDir)
{
    std::filesystem::create_directories(std::filesystem::path(outputDir.ToWCS()));
    auto document = MakeObject<Document>(inputFile);
    const int totalPages = document->get_Pages()->get_Count();
    if (totalPages == 0) {
        return;
    }
    const int partCount = Math::Min(3, totalPages);
    int startPage = 1;
    for (int partIndex = 0; partIndex < partCount; ++partIndex) {
        const int partSize = totalPages / partCount + (partIndex < totalPages % partCount ? 1 : 0);
        if (startPage > totalPages) {
            break;
        }
        const int endPage = startPage + Math::Min(partSize, totalPages - startPage + 1) - 1;
        auto part = MakeObject<Document>();
        for (int pageNumber = startPage; pageNumber <= endPage; ++pageNumber) {
            part->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageNumber));
        }
        part->Save(System::IO::Path::Combine(outputDir,
            String::Format(u"Three_Parts_{0}.pdf", partIndex + 1)));
        if (endPage == totalPages) { break; }
        startPage = endPage + 1;
    }
}
```

## 拆分为自定义页面组

这些组之外的页面将被省略。请调整组以匹配您的输入。

1. 创建输出目录。
1. 将输入 PDF 打开为一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用提供的组 {1, 2, 5} 和 {3, 4, 6, 7}。
1. 使用 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) 仅复制有效的页码。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存每个非空组。

```cpp
#include <system/io/path.h>
#include <filesystem>
#include <vector>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocumentsCustomPageGroups(String inputFile, String outputDir)
{
    std::filesystem::create_directories(std::filesystem::path(outputDir.ToWCS()));
    auto document = MakeObject<Document>(inputFile);
    const int totalPages = document->get_Pages()->get_Count();
    const std::vector<std::vector<int>> groups = {{1, 2, 5}, {3, 4, 6, 7}};
    int groupIndex = 1;
    for (const auto& group : groups) {
        auto part = MakeObject<Document>();
        for (int pageNumber : group) {
            if (pageNumber >= 1 && pageNumber <= totalPages) {
                part->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageNumber));
            }
        }
        if (part->get_Pages()->get_Count() > 0) {
            part->Save(System::IO::Path::Combine(outputDir,
                String::Format(u"Custom_Group_{0}.pdf", groupIndex)));
        }
        ++groupIndex;
    }
}
```

## 使用填充文件名进行拆分

1. 创建输出目录。
1. 将输入的 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) 将每页复制到新的 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 中。
1. 使用三位数的最小宽度保存每页，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)，例如 Page_001.pdf。

```cpp
#include <system/io/path.h>
#include <filesystem>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocumentsWithStableFilenames(String inputFile, String outputDir)
{
    std::filesystem::create_directories(std::filesystem::path(outputDir.ToWCS()));
    auto document = MakeObject<Document>(inputFile);
    const int totalPages = document->get_Pages()->get_Count();
    for (int pageNumber = 1; pageNumber <= totalPages; ++pageNumber) {
        auto part = MakeObject<Document>();
        part->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageNumber));
        part->Save(System::IO::Path::Combine(outputDir, String::Format(u"Page_{0:D3}.pdf", pageNumber)));
    }
}
```

## 拆分奇数页和偶数页

1. 创建输出目录。
1. 将输入 PDF 打开为一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 将奇数页复制到一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 中，并使用 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)。
1. 将偶数页复制到另一个文档中。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存每个非空结果。

```cpp
#include <system/io/path.h>
#include <filesystem>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocumentsOddEvenPages(String inputFile, String outputDir)
{
    std::filesystem::create_directories(std::filesystem::path(outputDir.ToWCS()));
    auto document = MakeObject<Document>(inputFile);
    const int totalPages = document->get_Pages()->get_Count();
    auto oddPages = MakeObject<Document>();
    for (int pageNumber = 1; pageNumber <= totalPages; pageNumber += 2) {
        oddPages->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageNumber));
    }
    if (oddPages->get_Pages()->get_Count() > 0) {
        oddPages->Save(System::IO::Path::Combine(outputDir, u"Odd_Pages.pdf"));
    }

    auto evenPages = MakeObject<Document>();
    for (int pageNumber = 2; pageNumber <= totalPages; pageNumber += 2) {
        evenPages->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageNumber));
    }
    if (evenPages->get_Pages()->get_Count() > 0) {
        evenPages->Save(System::IO::Path::Combine(outputDir, u"Even_Pages.pdf"));
    }
}
```
