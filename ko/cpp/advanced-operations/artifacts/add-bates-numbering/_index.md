---
title: "C++를 사용하여 PDF에 배츠 번호 매기기 추가"
linktitle: "배츠 번호 매기기 추가"
type: docs
weight: 10
url: /ko/cpp/add-bates-numbering/
description: "Aspose.PDF for C++를 사용하여 직접 또는 페이지네이션 API를 통해 6자리 배츠 번호 매기기 적용"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++를 사용하여 PDF 페이지에 순차적인 배츠 식별자 적용"
Abstract: "공유된 BatesNArtifact를 구성하고 AddBatesNumbering 또는 AddPagination을 통해 적용합니다. 두 가지 제공된 C++ 예제는 모든 문서 페이지에 번호 매기기 전에 입력 문서 앞에 빈 페이지 두 장을 추가합니다."
---

배츠 번호 매기기는 페이지에 순차적인 식별자를 할당합니다. 두 C++ 추가 예제 모두 전체 페이지 집합에 번호를 매기기 전에 입력 문서에 빈 페이지 두 장을 추가합니다. 이 동작은 기존 페이지에만 번호를 매기는 Python 예제와 다릅니다.

공유된 헬퍼는`000001`에서 시작하는 6자리 번호, 접두사 또는 접미사 없음, 하단 우측 배치를 설정합니다. 이 헬퍼를`bates-artifact.h`로 저장하여 해당 추가 예제 옆에 배치합니다. SDK를 구성하고 쓰기 가능한 출력 경로를 선택합니다.

## 공유된 배츠 아티팩트 구성

다음 도우미를 추가 예제 옆에 bates-artifact.h 파일로 저장하세요. 이는 문서 끝까지의 모든 페이지에 대해 1부터 시작하는 6자리 번호를 설정하며, 선행 및 후행 텍스트 없이 하단 우측 정렬과 명시적인 여백을 적용합니다.

1. [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/) 생성하기.
1. [PaginationArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/paginationartifact/) 속성을 사용해 페이지 범위와 하위 세트 설정하기.
1. [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/)에 자릿수, 시작 번호, 선행 텍스트 및 후행 텍스트 설정하기.
1. [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) 속성을 통해 정렬 및 여백 구성하기.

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

## 배츠 번호링 직접 추가

빈 페이지 두 개를 추가하고 공유된 배츠 아티팩트를 문서 페이지에 적용하기.

1. PDF 입력을 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/)를 사용하여 두 페이지를 추가하세요.
1. CreateBatesArtifact()를 호출하여 구성된 [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/)를 가져오세요.
1. 를 [PageCollectionExtensions::AddBatesNumbering()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollectionextensions/addbatesnumbering/)를 사용하여 적용하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 저장하세요.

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

## 페이지 매김을 통해 베이츠 번호 매기기 추가

동일한 헬퍼를 사용하되, PaginationArtifact 개체 컬렉션 내에 베이츠 아티팩트를 전달하여 AddPagination()을 호출합니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 두 페이지를 [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/)로 추가하세요.
1. CreateBatesArtifact()를 호출하고 결과를 [PaginationArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/paginationartifact/) 개체 목록에 추가하세요.
1. 문서 페이지 모음에 대해 [PageCollectionExtensions::AddPagination()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollectionextensions/addpagination/)를 호출하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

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

## 검사 및 제거 가이드 이동됨

<a id="delete-bates-numbering"></a>

이 작업에 대해서는 [베이츠 번호 지정 제거](/pdf/ko/cpp/remove-bates-numbering/)를 참조하세요.

## 관련 아티팩트 주제

- [베이츠 번호 지정 제거](/pdf/ko/cpp/remove-bates-numbering/)
- [PDF 아티팩트 사용하기](/pdf/ko/cpp/artifacts/)
