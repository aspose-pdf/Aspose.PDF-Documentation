---
title: "C++에서 PDF 문서 분할"
linktitle: "PDF 문서 분할"
type: docs
weight: 60
url: /ko/cpp/split-pdf-document/
description: "Aspose.PDF for C++를 사용하여 PDF 문서를 개별 페이지, 균형 잡힌 파트, 페이지 범위, 사용자 정의 그룹 또는 홀수/짝수 페이지로 분할합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 페이지를 범위 및 사용자 정의 그룹으로 분리"
Abstract: "Aspose.PDF for C++를 사용하여 PDF 문서를 개별 페이지, 균형 잡힌 파트 또는 선택된 범위로 분할하는 방법을 알아보세요. 또한 예제는 사용자 정의 페이지 그룹을 생성하고 홀수/짝수 페이지를 분리합니다."
---

Aspose.PDF for C++를 사용하여 PDF 문서를 개별 페이지, 균형 잡힌 파트, 페이지 범위, 사용자 정의 그룹 또는 홀수/짝수 페이지로 분할합니다.

## 개별 페이지로 분할

1. 출력 디렉터리를 생성하세요.
1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 1부터 시작하는 페이지 번호를 반복합니다.
1. 각 페이지에 대해 출력 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)로 복사하세요.
1. 각 부분을 Page_N.pdf로 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용해 저장하세요.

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

## 두 부분으로 분할

1. 출력 디렉터리를 생성하세요.
1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 중앙값을 계산하고, 홀수 페이지 수의 경우 추가 페이지를 첫 번째 파트에 할당합니다.
1. 비어 있지 않은 각 범위를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)을(를) 사용하여 새 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)로 복사하세요.
1. 각 파트를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)으로(로) 저장하세요.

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

## N 페이지마다 분할하기

1. pagesPerPart 값으로 양수를 지정하고 출력 디렉터리를 생성하세요.
1. 입력 파일 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 열기.
1. 최대 N 페이지까지의 각 연속적인 범위 계산하기.
1. 각 범위를 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)를 사용하여 새로운 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 복사하기.
1. 각 파트를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하기.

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

## 페이지 범위별로 분할하기

1. 출력 디렉터리를 생성하세요.
1. 입력 파일 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 지정된 범위 1–3, 4–6 및 7페이지부터 마지막 페이지까지를 사용하세요.
1. 범위의 끝을 문서 총 페이지 수로 제한하고 빈 범위는 건너뜁니다.
1. [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)를 사용해 각 범위를 복사한 후 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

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

## 첫 페이지를 분리합니다

1. 출력 디렉터리를 생성하세요.
1. 입력 파일 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 페이지가 없을 때 반환합니다.
1. 페이지 1을 새 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 복사하고 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.
1. 페이지 2부터 끝까지 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)를 사용하여 복사하고, 존재할 때 저장하세요.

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

## 마지막 페이지 분리

1. 출력 디렉터리 생성.
1. 입력 파일 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 페이지가 더 이상 없을 경우 종료합니다.
1. 마지막 페이지를 새로운 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)에 복사하고 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.
1. 원래 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)에서 마지막 페이지를 삭제하고, 선행 페이지가 존재할 경우 해당 페이지들을 저장하세요.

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

## 세 균형 있는 부분으로 분할

1. 출력 디렉터리를 생성하세요.
1. 입력 PDF을 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 최대 세 개의 빈이 아닌 파트를 사용하세요.
1. 나머지 페이지를 첫 번째 파트들에 분배합니다.
1. [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)를 사용하여 연속된 범위를 복사하고 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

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

## 사용자 정의 페이지 그룹으로 분할

이러한 그룹 외부의 페이지는 생략됩니다. 입력에 맞게 그룹을 조정하세요.

1. 출력 디렉터리를 생성하세요.
1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 공급된 그룹 {1, 2, 5} 및 {3, 4, 6, 7}을(를) 사용하세요.
1. 유효한 페이지 번호만 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)를 사용하여 복사하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 비어 있지 않은 각 그룹을 저장하세요.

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

## 패딩된 파일 이름으로 분할

1. 출력 디렉터리를 생성하세요.
1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)를 사용하여 각 페이지를 새 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 복사하세요.
1. 세 자리 최소 너비(예: Page_001.pdf)로 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 각 페이지를 저장하세요.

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

## 홀수 페이지와 짝수 페이지 분할

1. 출력 디렉터리를 생성하세요.
1. 입력 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 홀수 페이지를 하나의 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)에 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)로 복사하세요.
1. 짝수 페이지를 다른 문서로 복사하세요.
1. 비어 있지 않은 각 결과를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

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
