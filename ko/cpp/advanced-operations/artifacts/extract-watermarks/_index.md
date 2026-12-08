---
title: "C++에서 PDF 워터마크 세부 정보 추출"
linktitle: "워터마크 세부 정보 추출"
type: docs
weight: 50
url: /ko/cpp/extract-watermarks/
description: "Aspose.PDF for C++를 사용하여 첫 번째 PDF 페이지에서 워터마크 페이지 매김 아티팩트의 텍스트 및 사각형 읽기."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 워터마크 텍스트 및 범위 검사"
Abstract: "첫 번째 PDF 페이지에서 워터마크 아티팩트 속성 읽기. 이 예제는 워터마크 하위 유형을 가진 Pagination 아티팩트의 텍스트 및 경계 사각형을 출력합니다."
---

이 예제는 페이지 1만 검사합니다. 워터마크 이미지를 내보내거나 별도의 PDF를 생성하는 대신 일치하는 워터마크 아티팩트의 속성을 출력합니다.

입력 PDF는 최소한 한 페이지를 포함해야 합니다. Aspose.PDF for C++ SDK를 구성하고 PDF를 저장하는 예제에는 쓰기 가능한 출력 경로를 설정하십시오.

## 워터마크 텍스트 및 범위 읽기

일치하는 첫 번째 페이지의 페이지 매김 아티팩트에 대한 텍스트 및 범위를 인쇄합니다. 필터는 워터마크 하위 유형만 선택합니다.

1. PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 첫 번째 페이지에서 [Page::get_Artifacts()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/)를 반복합니다.
1. [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) 및 [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/)를 사용하여 필터링합니다.
1. [Artifact::get_Text()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_text/) 및 [get_Rectangle()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_rectangle/)를 인쇄합니다.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <iostream>
#include <Aspose.PDF.Cpp/Rectangle.h>

void ExtractWatermarkFromPdf(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& artifact : document->get_Pages()->idx_get(1)->get_Artifacts()) {
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            artifact->get_Subtype() == Artifact::ArtifactSubtype::Watermark) {
            std::cout << artifact->get_Text() << " " << artifact->get_Rectangle()->ToString() << std::endl;
        }
    }
}
```

## 관련 아티팩트 주제

- [워터마크 추가](/pdf/ko/cpp/add-watermarks/)
- [워터마크 제거](/pdf/ko/cpp/remove-watermarks/)
- [PDF 아티팩트 작업](/pdf/ko/cpp/artifacts/)
