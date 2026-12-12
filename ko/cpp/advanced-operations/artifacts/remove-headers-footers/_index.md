---
title: "C++에서 PDF 헤더 및 푸터 아티팩트 제거"
linktitle: "헤더 및 푸터 제거"
type: docs
weight: 110
url: /ko/cpp/remove-headers-footers/
description: "PDF의 첫 번째 페이지에서 Aspose.PDF for C++를 사용하여 헤더 및 푸터 쪽수 매기기 아티팩트 제거"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 헤더 및 푸터 쪽수 매기기 아티팩트 삭제"
Abstract: "헤더 또는 푸터 하위 유형이 있는 쪽수 매기기로 분류된 첫 페이지 아티팩트를 제거합니다. 예제는 다른 아티팩트 분류 및 일반 페이지 콘텐츠는 유지합니다."
---

이 예제는 1페이지만 처리하며, 헤더 또는 푸터 하위 유형이 있는 쪽수 매기기 아티팩트를 제거합니다. 단지 헤더 또는 푸터처럼 보일 뿐인 텍스트, 이미지, 주석은 이 필터로 선택되지 않습니다.

입력 PDF은 적어도 하나 이상의 페이지를 포함해야 합니다. Aspose.PDF for C++ SDK를 설정하고, PDF를 저장하는 예제에는 쓰기 가능 출력 경로를 사용하세요.

## 헤더 및 푸터 아티팩트 삭제

첫 번째 페이지에서 헤더 및 푸터 페이징 아티팩트를 모두 제거합니다. 다른 아티팩트 유형 및 하위 유형은 컬렉션에 그대로 남겨둡니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 첫 번째 페이지 [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) 컬렉션을 가져오세요.
1. [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/)에서 인덱스 1까지 역방향으로 이터레이션합니다.
1. [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/)는 페이징, [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/)는 헤더 또는 푸터를 확인하세요.
1. [ArtifactCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/delete/)와 일치하는 항목을 삭제하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;


void DeleteHeaderFooterArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifacts = document->get_Pages()->idx_get(1)->get_Artifacts();
    for (int i = artifacts->get_Count(); i >= 1; --i) {
        auto artifact = artifacts->idx_get(i);
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            (artifact->get_Subtype() == Artifact::ArtifactSubtype::Header
                || artifact->get_Subtype() == Artifact::ArtifactSubtype::Footer)) {
            artifacts->Delete(artifact);
        }
    }
    document->Save(outputFile);
}
```

## 관련 아티팩트 주제

- [헤더 및 푸터 추가](/pdf/ko/cpp/artifacts-header-footer/)
- [PDF 아티팩트 사용](/pdf/ko/cpp/artifacts/)
