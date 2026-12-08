---
title: "C++에서 PDF 배경 아티팩트 제거"
linktitle: "배경 제거"
type: docs
weight: 80
url: /ko/cpp/remove-backgrounds/
description: "Aspose.PDF for C++를 사용하여 첫 번째 PDF 페이지의 배경 페이징 아티팩트 제거."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 배경 페이징 아티팩트 삭제"
Abstract: "페이지 1에서 '페이징' 및 '배경'으로 분류된 아티팩트 제거. 이 예제는 문서를 저장하기 전에 아티팩트 컬렉션을 역순으로 반복합니다."
---

이 예제는 첫 번째 페이지만 처리하며, 유형이 '페이징'이고 하위 유형이 '배경'인 아티팩트를 삭제합니다. 일반 텍스트, 이미지 또는 주석으로 저장된 배경처럼 보이는 콘텐츠는 이 필터 범위를 벗어납니다.

입력 PDF에는 적어도 하나의 페이지가 포함되어야 합니다. Aspose.PDF for C++ SDK를 설정하고, PDF를 저장하는 예제에는 쓰기 가능한 출력 경로를 사용하세요.

## 배경 아티팩트 제거

페이지 1에서 배경 subtype의 페이징 아티팩트를 삭제합니다. 역순 반복을 사용하면 컬렉션이 줄어들 때 항목을 건너뛰는 문제를 방지합니다.

1. 입력 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 첫 번째 페이지 [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) 컬렉션을 가져오세요.
1. [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/)에서 인덱스 1까지 역순으로 반복합니다.
1. [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/)에 페이징과 [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/)에 배경이 있는지 확인하세요.
1. [ArtifactCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/delete/)으로 일치하는 항목을 삭제하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)으로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;


void RemoveBackground(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifacts = document->get_Pages()->idx_get(1)->get_Artifacts();
    for (int i = artifacts->get_Count(); i >= 1; --i) {
        auto artifact = artifacts->idx_get(i);
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            artifact->get_Subtype() == Artifact::ArtifactSubtype::Background) {
            artifacts->Delete(artifact);
        }
    }
    document->Save(outputFile);
}
```

## 관련 아티팩트 주제

- [배경 추가](/pdf/ko/cpp/add-backgrounds/)
- [PDF 아티팩트 사용](/pdf/ko/cpp/artifacts/)
