---
title: "C++에서 PDF의 페이지 번호 삽입 요소(artifacts) 수 계산"
linktitle: "삽입 요소(artifacts) 수 계산"
type: docs
weight: 40
url: /ko/cpp/counting-artifacts/
description: "Aspose.PDF for C++를 사용하여 첫 번째 PDF 페이지에서 워터마크, 배경, 머리글, 바닥글 페이지 번호 삽입 요소(artifacts) 수 계산"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF의 페이지 번호 삽입 요소(artifacts)를 하위 유형별로 수 계산"
Abstract: "첫 번째 페이지 삽입 요소(artifacts) 모음을 페이지 번호 삽입 요소(Pagination) 항목으로 필터링한 후 네 가지 표준 하위 유형의 수를 계산합니다. 해당 함수는 존재하지 않는 하위 유형에 대해 0을 출력하며, PDF를 수정하거나 저장하지 않습니다."
---

첫 번째 페이지 삽입 요소(artifacts) 모음을 검사하여 워터마크, 배경, 머리글, 바닥글 하위 유형의 수를 계산합니다. 기타 삽입 요소(artifacts) 유형 및 하위 유형은 건너뜁니다.

입력 PDF는 최소한 하나 이상의 페이지를 포함해야 합니다. Aspose.PDF for C++ SDK를 구성하고, PDF를 저장하는 예제의 경우 쓰기 가능한 출력 경로를 설정합니다.

## 하위 유형별 페이징 아티팩트 개수 집계

네 개의 카운터를 초기화하고, 유형이 페이징이 아닌 아티팩트는 건너뛰며, 인식된 각 하위 유형에 대해 해당 카운터를 증가시킵니다. 수정된 PDF를 저장하지 않고 카운트 결과만 출력합니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 첫 번째 페이지 [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) 컬렉션을 반복합니다.
1. [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/)를 확인하고, 페이징이 아닌 아티팩트는 건너뜁니다.
1. [Artifact::get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/)를 기준으로 워터마크, 배경, 헤더, 푸터를 각각 카운트합니다.
1. 네 개의 카운터 값을 출력하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <iostream>

void CountPdfArtifacts(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    int watermarks = 0, backgrounds = 0, headers = 0, footers = 0;
    for (auto& artifact : document->get_Pages()->idx_get(1)->get_Artifacts()) {
        if (artifact->get_Type() != Artifact::ArtifactType::Pagination) continue;
        switch (artifact->get_Subtype()) {
        case Artifact::ArtifactSubtype::Watermark: ++watermarks; break;
        case Artifact::ArtifactSubtype::Background: ++backgrounds; break;
        case Artifact::ArtifactSubtype::Header: ++headers; break;
        case Artifact::ArtifactSubtype::Footer: ++footers; break;
        default: break;
        }
    }
    std::cout << "Watermarks: " << watermarks << "\nBackgrounds: " << backgrounds
              << "\nHeaders: " << headers << "\nFooters: " << footers << std::endl;
}
```

## 관련 아티팩트 주제

- [워터마크 세부 정보 추출](/pdf/ko/cpp/extract-watermarks/)
- [워터마크 제거](/pdf/ko/cpp/remove-watermarks/)
- [배경 제거](/pdf/ko/cpp/remove-backgrounds/)
- [헤더 및 바닥글 제거](/pdf/ko/cpp/remove-headers-footers/)
- [PDF 아티팩트 작업](/pdf/ko/cpp/artifacts/)
