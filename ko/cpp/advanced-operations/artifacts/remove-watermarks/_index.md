---
title: "C++에서 PDF 워터마크 아티팩트 제거"
linktitle: "워터마크 제거"
type: docs
weight: 90
url: /ko/cpp/remove-watermarks/
description: "Aspose.PDF for C++를 사용하여 PDF의 첫 번째 페이지에서 워터마크 페이징 아티팩트만 제거합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 워터마크 페이징 아티팩트 삭제"
Abstract: "첫 번째 페이지의 아티팩트 중 페이징(Pagination) 유형 및 워터마크(Watermark) 하위 유형에 해당하는 항목을 필터링한 후, 일치하는 항목을 삭제합니다. 일반 텍스트, 이미지 또는 주석으로 표현된 워터마크는 문서 내에 그대로 유지됩니다."
---

예제는 첫 번째 페이지에서 페이징(Pagination) 유형 및 워터마크(Watermark) 하위 유형을 가진 아티팩트만 삭제합니다. 일반 페이지 텍스트, 이미지 또는 주석으로 저장된 가시적 워터마크는 PDF에 그대로 남아 있습니다. 이 예제는 다른 페이지의 아티팩트를 스캔하거나 수정하지 않습니다.

입력 PDF는 최소 한 페이지 이상 포함되어야 합니다. Aspose.PDF for C++ SDK를 설정하고, PDF를 저장하는 예제에 대해 쓰기 가능 출력 경로를 사용하세요.

## 워터마크 아티팩트 삭제

각 일치하는 첫 번째 페이지 아티팩트를 삭제하기 전에 Type과 Subtype을 모두 확인합니다. 역순 반복은 삭제 후 항목 건너뛰기를 방지합니다.

1. 입력 파일 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 첫 번째 페이지 [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) 컬렉션을 가져오세요.
1. [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/)에서 인덱스 1까지 역순으로 반복합니다.
1. [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/)에 대한 페이징과 [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/)에 대한 워터마크를 확인하세요.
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


void DeleteWatermarkArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifacts = document->get_Pages()->idx_get(1)->get_Artifacts();
    for (int i = artifacts->get_Count(); i >= 1; --i) {
        auto artifact = artifacts->idx_get(i);
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            artifact->get_Subtype() == Artifact::ArtifactSubtype::Watermark) {
            artifacts->Delete(artifact);
        }
    }
    document->Save(outputFile);
}
```

## 관련 아티팩트 주제

- [워터마크 추가](/pdf/ko/cpp/add-watermarks/)
- [워터마크 세부 정보 추출](/pdf/ko/cpp/extract-watermarks/)
- [PDF 아티팩트 작업](/pdf/ko/cpp/artifacts/)
