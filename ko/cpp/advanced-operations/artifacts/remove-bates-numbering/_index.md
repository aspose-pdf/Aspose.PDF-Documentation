---
title: "C++에서 PDF Bates 번호 매기기 제거"
linktitle: "Bates 번호 매기기 제거"
type: docs
weight: 100
url: /ko/cpp/remove-bates-numbering/
description: "Aspose.PDF for C++를 사용하여 문서 페이지 모음에서 Bates 번호 매기기 제거."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 페이지에서 Bates 식별자 제거"
Abstract: "모든 문서 페이지를 PageCollectionExtensions::DeleteBatesNumbering에 전달하고 결과를 저장합니다. 이 작업은 임의의 페이지 번호 텍스트가 아닌 Bates 번호 매기기를 대상으로 합니다."
---

전체 문서 페이지 모음을 DeleteBatesNumbering()에 전달합니다. 첫 번째 페이지 아티팩트 예제와 달리, 이 함수는 문서 전반에 걸친 Bates 번호 매기기를 처리합니다.

SDK를 구성하고 쓰기 가능한 출력 경로를 선택합니다.

## 베이츠 번호 삭제

페이지 컬렉션 확장 메서드를 통해 베이츠 번호를 제거합니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 문서 페이지를 [PageCollectionExtensions::DeleteBatesNumbering()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollectionextensions/deletebatesnumbering/)에 전달하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <Aspose.PDF.Cpp/Artifacts/Pagination/PageCollectionExtensions.h>

void DeleteBatesNumbering(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    PageCollectionExtensions::DeleteBatesNumbering(document->get_Pages());
    document->Save(outputFile);
}
```

## 관련 아티팩트 주제

- [베이츠 번호 추가](/pdf/ko/cpp/add-bates-numbering/)
- [PDF 아티팩트 사용](/pdf/ko/cpp/artifacts/)
